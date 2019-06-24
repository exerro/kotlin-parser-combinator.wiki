# Streams

A stream (`TextStream`) is an abstract type with some methods used to read characters. There are currently two sub-types `StringTextStream` and `FileTextStream`.

As mentioned previously, parsers (`P<T>`) take an input state `PState` which is itself a wrapper around `Lexer` which generates tokens using a `TextStream`. The `parse` function built in is a utility that lets you avoid this boilerplate, however, sometimes you want a bit more control over how tokens are generated or the stream you're using.

# Lexers

A `Lexer` is a class used to generate tokens using some token generator method. You give it an input stream, and some functions for generating tokens and skipping whitespace, and it handles the rest (including error generation).

There are some utility functions in `LexerTools` that facilitate the easy creation of default(ish) lexers, combined using the operator `lexUnion`.

For example, `LexerTools.keywords(true, "a", "b") lexUnion LexerTools.integers()` will create a token generator creating keywords, identifiers, and integers, and erroring on anything else.

# Tokens

Tokens are a triple of `type`, `value`, and `position`. `type` can be any string, although default ones e.g. `TOKEN_IDENT` are defined and should be used wherever possible. `value` represents the value of the token, and `position` is the position in the source stream that it was read from.

# `PResult`

A parser yields a `PResult<T>`, not a `T` directly. This allows it to return either a success with a new state (`POK<T>`) or a failure `PFail<T>`. There are extension methods on `PResult<T>` defined in the documentation, that let you handle these cases slightly better.

# Proper parsing

So far we've been using `parser parse "text"`. This is very inflexible. For any proper parsing, you'll want to handle errors yourself and control the input state more.

```kotlin
fun <T> betterParse(inputStream: TextStream, parser: P<T>): PResult<T> {
    val lexer = Lexer(inputStream, LexerTools.keywords("a", "b") lexUnion LexerTools.defaults)
    val state = PState(lexer)
    return parser(state)
}

fun <T> betterHandle(inputStream: TextStream, result: PResult<T>) {
    when (result) {
        is POK -> println("Success! Parsed ${result.value}")
        is PFail -> println("Failure! Error: ${result.getString(inputStream)}")
    }
}
```