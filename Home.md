The following are some musings on a hypothetical programming language titled Sanity. This document is highly experimental, unedited, and incomplete.

### Overview

To explore a strictly-typed, compiled language, but one that takes a different approach to object orientation. Sanity contains no traditional functions or methods, but only classes and something called "faces", which are akin to interfaces or a form of duck typing, while at the same acting like the main containers of imperative programming in the language.

The mental leap you have to make when examining Sanity is that, unlike most imperative languages which abstract problems as "organized data and operations on that data", it abstracts problems as "data and views on data". Operations on data in Sanity occur as byproducts of viewing it.

The fundamental construct of Sanity is the formal operation `A(B)` where `A` and `B` are objects. In this construct, `A` is referred to as the "consumer" and `B` the "producer". The flow of data between `A` and `B` in this case is determined by the best inferred or specified interface between them, provided by the `face` facility of Sanity.

### Variables, Primitives, First-Class Objects

Primitives, for the sake of argument, are `int`s, `float`s, `string`s, and `bool`s. Slices and maps are also first-class objects as in Python, Go, and elsewhere.

Variable declarations and assignments happen naturally:

```javascript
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
```

### Classes

A class consists of a number of fields, which are private and not accessible outside of the class. Classes allow the user to group data into logical structures, just like in traditional object orientation.

```javascript
class Person {
  name string
  age string
}

var p = Person()
```

In Sanity, like in Java, everything is an object and has the reserved type `object`.

### Faces

There are no methods or functions in Sanity. Instead, all operations on data happen inside of "views" on that data called `face`s. To understand `face`s, ask yourself, "How can I understand a Person through the interface of a string?" In other words, a Person object might be consuming or producing (being "viewed as") a `string`, and a `face` allows you to define this behavior:

```javascript
class Person {
  name string
  age int
  face (string) as name
}
```

Here, the line `face (string) as name` is syntactic sugar for

```javascript
face (s string) {
  name = s 
}
```

which is essentially a constructor or attribute setter for the `name` field. This `face` has no identifier (see below), and so it will be the default way that `Person` objects consume strings. In other words, it allows one to write:

```javascript
p = Person("Jake")
```

which instantiates a `Person` object, and sets its `name` field to `"Jake"`. This construction is actually quite subtle because despite looking familiar, it does not work the way that you would expect. Here, we have the construction `A(B)` where `B` is an object of type `string`, and `A` is an object of type `class`. `A` is the consumer, so when `B` is sent to it, the object `A` looks to infer the best `face` defined on `Person` to handle a flow of data of prototype `(string)`. The `face` that it finds is of course

```javascript
face (string) as name
```

and because `A` is the consumer, the data (`"Jake"`) flows into this interface and is assigned to the variable `name`.

On the other hand, let's suppose we wanted to print `p`, above. We would write:

```javascript
print(p)
````

In this case, `print` is a class which defines a `face` which prints `string`s, and because `p` is a producer in this case, Sanity looks for the best face that produces data of prototype `(string)`. Of course, it finds `face (string) as name` which means it produces the value of `name` to the print function.

In other words, the `face` we have defined is in some sense a constructor; but in another sense, it is a way of viewing a `Person` through the interface of a `(string)` *whether we're reading or writing it*.

We can define other "constructor-like" faces:

```javascript
class Person {

  // instance variables
  name string
  age int

  // a string face
  face (string) as name
  
  // an int face
  face (int) as age

  // a string and int face
  face (string, int) as (name, age)
}

// define a Person that only has a name, but no age
p = Person("Jake")

// define a Person that only has an age, but no name
p = Person(100)

// define a Person with both
p = Person("Jake", 100)
```

#### Faces of instances

Now, `face`s apply to instances of objects as well, so calling

```javascript
p = Person("Jake")
p("Blake")
```

causes the same behavior that the `Person` `p` is now known as `"Blake"`.

#### Faces as producers or consumers

```javascript
class Person {

  first, last string

  // constructor
  face (string, string) as (first, last)
  
  // a view of Person as a full name
  face FullName (string) {
    yield first + ' ' + last
  }
}
```

In this case, we define a `face` on `Person` called `FullName`, which represents a view on the `Person` as his full name and has the data prototype `(string)`. In other words, a `Person` object is now a full name string when regarded through the lens of a `string`.

```javascript
p = Person("Jake", "B")
print(p)
```

would then print

```javascript
// => "Jake B"
```

since the `print` class looks for the best `(string)`-prototyped `face` that is available on `p`.

Also, notice that there are no `return` statements in Sanity, only `yield`s, which work similarly to the `yield` keyword in Python. The fact that his `face` performs a `yield` means that, as is, it can only be used as a consumer, but not a producer, interface. In other words, the statement

```javascript
p = Person("haha")
```

would produce an error, since even though we have a `face` that is defined for data of prototype `(string)`, this `face` cannot consume this data but only produce it. In order for the above to work, we would have to add a `face` to consume such data, perhaps something like:

```javascript
face LastName (string) as last
```

Note that doing this would also break a `print(p)` statement, since `print` now doesn't know whether to use the `LastName` or `FullName` face for output (and this would cause a compile-time error). You could rectify this by taking a position on what the `(string)`-type view of `Person` should be for `print`:

```javascript
print(p.LastName)
print(p.FullName)
```

#### Static fields

```javascript
class TextCleaner {

  // static class variables
  static {
    regex = Regex("\\s+")
  }

  // instance variables
  data string

  // anonymous (string) face
  face (string) as data

  // a view of the data as Cleaned data
  face Cleaned (string) {
    // yield a view of the data with all
    // whitespace replaced
    yield regex.Replaced(data)
  }
}
```

#### Abstract classes

Abstract classes work in the expected way.

```javascript
abstract class Animal {
  name string
  face (string) as name
 
  // create an abstract face
  abstract face Message (string) 
}

class Lion as Animal {
  face Message (string) {
    yield "roar"
  }
}

class Cat as Animal {
  face Message (string) {
    yield "meow"
  }
}
```