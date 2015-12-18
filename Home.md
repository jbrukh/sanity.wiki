The following are some musings on a hypothetical programming language titled Sanity. This is highly experimental and incomplete.

### Overview

To explore a strictly-typed, compiled language, but one that takes a different approach to object orientation. Sanity contains no traditional functions or methods, but only classes and something called "faces", which are akin to interfaces or a form of duck typing, while at the same acting like the main containers of imperative programming in the language.

The mental leap you have to make when examining Sanity is that, unlike most imperative languages which abstract problems as "organized data and operations on that data", it abstracts problems as "data and views on data". Operations on data in Sanity occur as byproducts of viewing it.

The fundamental construct of Sanity is the formal operation `A(B)` where `A` and `B` are objects. In this construct, `A` is referred to as the "consumer" and `B` the "producer". The flow of data between `A` and `B` in this case is determined by the best inferred or specified interface between them, provided by the `face` facility of Sanity.

### Variables, Primitives, First-Class Objects

Primitives, for the sake of argument, are `int`s, `float`s, `string`s, and `bool`s. Slices and maps are also first-class objects as in Python, Go, and elsewhere.

Variable declarations and assignments happen naturally:

    // declare some variables, they are set to default values: 0, 0, 0, 0, ""
    number int
    a, b, c int
    s string
   
    // assignment
    number = 10
    var number = 10
    var number string = 10

    // slices
    x = [1, 2, 3]
    x[1:]

    // maps
    var x map
    x["a"] = 11

### Classes

A class consists of a number of fields, which are private by default. Classes allow the user to group data into logical structures, just like in traditional object orientation.

```
class Person {
  name string
  age string
}

var p = Person()
```

In Sanity, like in Java, everything is an object and has the reserved type `object`.

### Faces

There are no methods or functions in Sanity. Instead, all operations on data happen inside of "views" on that data called `face`s. To understand `face`s, ask yourself, "How can I understand a Person through the interface of a string?" In other words, a Person object might be consuming or producing (being "viewed as") a `string`, and a `face` allows you to define this behavior:

```
class Person {
  name string
  age int
  face (string) as name
}
```

Here, the line `face (string) as name` is syntactic sugar for

```
face (s string) {
  name = s 
}
```

which is essentially a constructor or attribute setter for the `name` field. This `face` has no identifier (see below), and so it will be the default way that `Person` objects consume strings. In other words, it allows one to write:

```
p = Person("Jake")
```

which instantiates a `Person` object, and sets its `name` field to `"Jake"`.
