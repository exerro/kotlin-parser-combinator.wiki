# Sequences

## Overview

When parsing something, it's often easier to think of it as "parse this thing as 'x', parse this thing as 'y', return some function of 'x' and 'y'". For example, if you were to parse an `if` statement, you might want to be able to write (pseudocode):

```
parse "if"
parse "("
condition = parse(expression)
parse ")"
body = parse(block)
if (parse("else"))
    elseBody = parse(block)
return IfStatement(condition, body, elseBody)
```

Sequences let us do exactly that.

## Creating a sequence

You make a sequence very similar to how you'd create a parser, but using `parser.sequence { ... }`.

> Note, `parser { sequence { ... } }` is also valid, but allows a mistake that'll be mentioned later on.

First, let's create parsers for the individual parts, using some new builtin parsers and parser operators.

Usage | Description
-|-
`symbol(s)` | Matches symbol tokens (or a series of connected symbol tokens) with the value `s`
`integer` | Matches integers
`optional(p)` | A parser matching `p` optionally, returning `null` if `p` doesn't match.

```kotlin
val expressionParser = parser { integer }
val blockParser = parser { symbol("{") andThen symbol("}") } // not going with anything fancy here
```

Now, to create the sequence parser:

```kotlin
val ifStatementParser = parser.sequence {
    p { identifier("if") } // identifier will be replaced with keyword in following tutorials
    p { symbol("(") }
    val condition = p { expressionParser }
    p { symbol(")") }
    val block = p { blockParser }
    val elseBlock = if (p { optional(identifier("else")) } != null) p { blockParser } else null

    IfStatement(condition, block, elseBlock)
}
```

Now to parse it:

```kotlin
fun main() {
    println(ifStatementParser parse "if (5) {} else {}")
}
```

## Notes

Sequences work in a very weird way due to the underlying structure of the parsers. Therefore, `p` needs to be called with a parser to actually get its result correctly. An example of some incorrect code would be:

```kotlin
val ifStatementParser = parser.sequence {
    ...
    val condition = expressionParser
    ...
}
```

Clearly, this just binds the value of `expressionParser` (a parser) to `condition`, not the result of parsing the input using `expressionParser`. The correct usage, as shown originally, is `p { expressionParser }`. It may be easy to miss this, particularly with things like `symbol("(")` as the result isn't being stored anywhere, so be careful.

### For haskell-ers

This is a monadic parser combinator library. The underlying code uses `bind` a lot, which is very similar to an appropriately defined `>>=`. `sequence { ... }` is very similar under normal usage to haskell's `do`-notation, as shown below.

#### KPC-sequence

Sequence syntax | Desugared syntax
-|-
`sequence { k }` | `value(k)`
`sequence { val x = p { parser }; ... }` | `parser bind { x -> ... }`

#### Haskell-do

Do syntax | Desugared syntax
-|-
`do { return k }` | `return k`
`do { x <- parser; ... }` | `parser >>= (\x -> ...)`

The `sequence` looks rather ugly here, but works itself out with longer sequences and fits more with the imperative style of Kotlin.
