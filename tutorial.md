### Introduction

These are a series of tutorials explaining how to use the library and what it can do. All tutorials will have a backing set of source files in [`example/tutorial/`](/exerro/kotlin-parser-combinator/tree/master/example/tutorial).

### Index

* [Hello world](#hello-world-parser)
* [Sequences](#Tutorial-sequences)
* [Streams and tokens](#Tutorial-streams-tokens)

# Hello world parser

First of all, ensure you have a jar file (downloaded from the [releases](/exerro/kotlin-parser-combinator/releases) page) set up correctly in your project. It has no external dependencies.

Most of the parser functions are within the `parser` object (acting as a namespace). There is an overloaded call operator on this object, allowing you to call `parser { ... }` where `...` will have parser functions in scope. This will be used throughout the tutorial.

## Parsing a token

```kotlin
val tokenParser = parser { token }
```

Yep, it's that simple. `tokenParser` will have type `P<Token>` which is an alias to `(PState) -> PResult<Token>`. In fact, all parsers are just functions taking an input state and outputting some result; either a success with a value and the next state or an error message.

Now, to parse some text using this:

```kotlin
fun tokenParserTest() {
    println(tokenParser parse "hello")
}
```

Again, super simple. This is, in fact, a little too simple. It's shorthand for a few more complicated operations which will be covered in a later tutorial.

Now we just need to parse "hello world", and error on other inputs. For this, we'll use the `andThen` operator. It takes in two parsers, and outputs a parser matching the first, then the second, and capturing the result of both in a `Pair`. In other words, `(a: P<A> andThen b: P<B>): P<Pair<A, B>>`. We'll also use the `identifier(value)` function. This matches an identifier with a particular value.

```kotlin
val tokenParser = parser {
    identifier("hello") andThen identifier("world")
}

fun tokenParserTest() {
    println(tokenParser parse "hello world")
    println(tokenParser parse "hello") // this will throw an error: Expecting identifier ('world'), got EOF ('EOF')
}
```

To summarise, we've created a parser `tokenParser` that will parse `"hello world"` and print the output to the screen, or give an informative error message otherwise.