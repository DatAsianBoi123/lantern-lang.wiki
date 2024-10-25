# Operators

The basic ones are obvious, but there are some special operators not found in other languages.

## Pipe

The `Pipe` operator maps the `some` value of an `option` into another value.

**Syntax:** `<expr> | <expr>`

### Examples
```la
assert_eq(some(10) | 50, some(50))
assert_eq(none | 50, none)
```

## Pipe Block
The `Pipe Block` operator is similar to the [Pipe](#pipe) operator,
except for the fact that in `Pipe Block` operations, the ok value can be accessed via the `in` variable.

In the case of `option`s, the `in` variable is set to its `some` value.

In the case of `result`s, the `in` variable is set to its `ok` value.

**Syntax:** `<expr> |? <block>`

### Examples
```la
assert_eq(some(10) |? { ret in + 5 }, some(15))
assert_eq(none |? { ret in + 5 }, none)
```

## Coerce
The `Coerce` operator is used to turn an `option(type)` into a value by providing a default value.

**Syntax:** `<expr> ~ <expr>`

### Examples
```la
assert_eq(some(10) ~ 5, 10)
assert_eq(none ~ 5, 5)
```

## Coerce Block
The `Coerce Block` operator is similar to the [Coerce](#coerce) operator,
except for the fact that in `Coerce Block` operations, the error value can be accessed via the `in` variable.

In the case of `option`s, the `in` variable is set to `null`, since there is no value.

In the case of `result`s, the `in` variable is set to its `err` value.

**Syntax:** `<expr> ~? <block>`

### Examples
```la
assert_eq(some(10) ~? { ret 5 }, 10)
assert_eq(none ~? { ret 5 }, 5)
```

## Branch
The `Branch` operator is used to short-circuit out of a block if an expression is `none`.
The `in` variable is also accessible in the same way as a [Coerce Block](#coerce-block).

If present, the operation short-circuits with the return value of the block after the `Branch` operator. This block has access to the `in` variable.
If a block is not present after the `Branch` operator, an implicit block is added, returning either `none` or `err(in)`, depending on the context.

`<expr> ?` is the same as `<expr> ? { ret none }` or `<expr> ? { ret err(in) }`, depending on if `<expr>` is an `option` or a `result`, respectively.

**Syntax:** `<expr> ? <?block>`

### Examples
```la
fun try_add(left: option(num), right: num): num {
    ret left ? { ret -1 } + right
}

fun try_add_options(left: option(num), right: option(num)): option(num) {
    ret some(left? + right?)
}

assert_eq(try_add(some(10), 5), 15)
assert_eq(try_add(none, 5), -1)

assert_eq(try_add_options(some(10), some(15)), 25)
assert_eq(try_add_options(none, some(15)), none)
assert_eq(try_add_options(some(10), none), none)
assert_eq(try_add_options(none, none), none)
```

