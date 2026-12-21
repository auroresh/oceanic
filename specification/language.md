# LANGUAGE.md

This file defines and gives the language named *Oceanic*. This language is the primary language used throughout `OceanicLinux`.

The Oceanic programming language is a minimal functional (FP) embeddable language. It aims to have a minimal core implementation while providing enough functionality for general purpose programming.

## Overview

Each program in Oceanic is a single expression. A file may be filled with top-level declarations such as value bindings, `type` aliases, `ability`/`impl` blocks, `import` statements and `expect` assertions.

There are no statements, mutable variables or built-in I/O side effects in Oceanic.

## Structure

A program in Oceanic (defined with file endings of `oceanic`/`ocean`) may consist of the following lexical tokens:

### Whitespace & Comments

Any Unicode whitespace characters seperate tokens and are otherwise insignificant to the syntax of an Oceanic program. Comments on a line begin with `#` and run to the end of the line, any tokens following a `#` are ignored.

Example:

```
<code> # Hello! I'm a comment
```

### Identifiers

In Oceanic a normal value or type variable identifier starts with any non-uppercase Unicode alphabetic character followed by any Unicode alphanumeric characters or `_`. An example of this form is `my_variable`.

Tags, type constructors and abilities (explained in a later section) start with an uppercase Unicode character followed by any Unicode alphanumeric character or `_`. An example of this form is `Monad`.

In certain positions the `_` identifier may be used. This discards any bindings in patterns, (ex. `{a: _}`), or marks an ommitted slot in partial type constructor applications (ex. `Outcome(_, e)`).

#### Reserved Keywords

The following lowercase words cannot be used as value identifiers as they are reserved elsewhere: `match`, `overload`, `if`, `type`, `expect`, `import`, `ability`, `impl`, and contextually: `then`, `else`, `as` and `where`.

### Literals

There are multiple literal formats, for numeric and string literals.

#### Numeric Literals

All numeric literals allow `_` as a visual seperator of digits.

A normal integer `Int`-type value in Oceanic is permitted in the following formats:

- **Decimal**: `0`, `42`, `1_000_000`, `-42`.

- **Hexadecimal**: `0xFF`, `0X1a_2b`, `-0x10`.

- **Binary**: `0b1010_0101`, `0B11`

- **Octal**: `0o7555`, `0O10`

A normal floating point `Float`-type value in Oceanic is permitted in the following formats:

- **Decimal**: `3.14`, `1_234.5_6`, `-0.5`

- **Leading/Trailing Dot**: `.5`, `-.25_5`, `42.`

- **Scientific Notation**: `1e3`, `1.5e-2`, `.5e+2`, `2_0E+1_0`

### String Literals

A plain string literal may span multiple lines and begins with `"` and ends with `"`, the set of supported escape sequences in a string literal are:

- **Standard**: `\n`, `\t`, `\r`, `\e`, `\"` and `\\`

- **Hexadecimal**: `\x00` through `\x7f` (2-digit ASCII hex, e.g. `\x1b`)

- **Octal**: `\0` through `\177` (1-to-3-digit ASCII octal, e.g. `\033`)

Hexadecimal and octal escapes above `0x7f` are rejected at parse time.

Expressions are evaluated inside of curly braces `{expr}` in *format* strings, which are special strings that have `f` prepended `f"`. To use the literal `{` or `}` in these strings, use `{{` and `}}` respectively. The `expr` must evaluate to a `Str`.

### Operators

Operators are composed of characters from the ASCII set: `+`, `^`, `*`, `/`, `%`, `-`, `:`, `=`, `<`, `>`, `!`, `&`, `|` excluding the reserved special set of `=`, `:`, `|` and `=>` which are used as syntactical elements of Oceanic. They are further permitted to be composed of characters from:

- Unicode math symbols: `× ÷ ± ¬ · • ▸ ▹ ◁ ▷`
- Arrows: `U+2190..=U+21FF`
- Mathematical operators: `U+2200..=U+22FF`
- Misc Math & Supplemental Arrows: `U+27C0..=U+27FF`, `U+2900..=U+29FF`
- Supplemental Math Operators: `U+2A00..=U+2AFF`

Any infix operator in Oceanic can be defined as a normal function, an example:

```
(|>) = |x, f| f(x);


# or
(∘) = |f, g| |x| f(g(x)); 
```

and referenced as a first-class value via the same name as the function definition, etc. `(+)` or `(∘)`. The precedence of operators is determined by the operator's leading character, with `??` as an exception. The following table illustrates these precedence levels where 7 is the highest and 1 is the lowest:

| precedence | character                                                                                     | associativity     |
|------------|-----------------------------------------------------------------------------------------------|-------------------|
| 7          | `^`                                                                                           | right             |
| 6          | `*`, `/`, `%`, `×`, `÷`, `·`, `⋅`, `∙`, `⊗`, `⊘`, `⊙`, `∘`, `⋆`                               | left              |
| 5          | `+`, `-`, `±`, `⊕`, `⊖`, `∪`, `∩`, Unicode math/arrow ops                                     | left              |
| 4          | `:`                                                                                           | right             |
| 3          | `=`, `<`, `>`, `!`, `≠`, `≤`, `≥`, `⩽`, `⩾`, `≈`, `≡`, `∈`, `∉`, `⊂`, `⊃`, `⊆`, `⊇`, `⊢`, `⊨` | left              |
| 2          | `&`, `∧`, `??`                                                                                | left (`??` right) |
| 1          | `\|`, `∨`, `▸`, `▷`                                                                           | left              |

There are also the special prefix unary operators: `-expr` for negative, and `!expr` for logical negation. 

`!expr` desugars to `not(expr)`. Directly before a numeric literal `-` is parsed as part of the signed literal; otherwise `-expr` desugars to `neg(expr)`. 

The operators `a && b`, `a || b` and `a ?? b` are special short circuiting operators which only execute the second `b` element when necessary. 

`(&&)` and `(||)` may also be referenced as first-class functions from the prelude (where they are strict), whereas `(??)` is infix-only and cannot be referenced as a first-class value.

## Expressions

This section details the expressions of Oceanic. Trailing commas are permitted in records, tuples, lists, call arguments, patterns, type records/unions, ability blocks and `match` blocks.

### Bindings

A binding in Oceanic produces an immutable lexically-scoped value under a name. There are multiple ways to create a binding:

- **Unannotated**: `x = 42;`
- **Type-annotated**:  `x: Int = 42;`
- **Standalone type-first definition**: `identity: Int -> Int; identity = |x| x;`

A simple name bound to a lambda is introduced inside the lambda body such that it can be recursed upon without any special keywords, this binding is monomorphised to the same type as the definition:

```
# simple...
f = |x| ... f(...);

# this will work because `xs` and `rest` are both List(_)
count = |xs| match xs {
    [] => 0,
    [_, ..rest] => 1 + count(rest),
};
```

### Records, Tuples and Fields

A record is a set of key & value pairings, which can be constructed using record syntax: `{ x: 1, y: 2 }`, or `{ x, y }` when binding names match field names in the current lexical scope. Field names must match the value identifiers as specified above.

The empty record `{}` serves as the unit value in Oceanic. One can access fields on a record using `record.field` 

A tuple is simply a record where the field names are numerical, `(a, b)` is syntatic sugar for `{ _0: a, _1: b }`. One can access the tuple fields through `pair.0`, or `pair.1` or `pair._0`. Standalone `.0` is a float though.

A standalone `.field` or `._0` is a field-accessor function shorthand which desugars to `|__r| __r.field` / `|__r| __r._0`. For example: 

```
list_map(pts, ._0)
```

Since standalone `.0` is a float, tuple accessor shorthands use `._0`, `._1`, etc.

A record can be updated using `{ r | x: 10 }` where `r` already contains a field of name `x`, and this produces a new record with `x` replaced.

A record can have a new row added using `{ z: 3, ..r }` where `r` lacks `z`, and produces a new record extending `r` with `z`. This can occur in any position, such as leading `{ ..r, z: 3 }`, middle `{ x: 3, ..r, y: 2 }` or trailing (above).

Multiple records can also be spread into a single record literal, e.g `{ ..a, ..b, c: 3 }` provided all spreads except at most **one** resolve into a statically known closed record type at the spread/merge location. 

Tuples do not support spread syntax like above (use lists!).

### Tags

Tags are simple values which can be empty or store other values. They do not need to be defined and are simply created wherever used with the tag identifier syntax specified above.

A tag can have no payload, such as `None`, `True`, `False` or `Empty`.

A tag can have a single payload such as `Some(42)` or `Ok("Sa fadla")`.

Or multiple payloads such as: `Rect(3.0, 4.0)`. This desugars to a tuple of the values contained: `Rect((3.0, 4.0))`, which further desugars to `Rect({ _0: 3.0, _1: 4.0})`. In a pattern this can be matched directly to `Rect(w, h)`.

### Lists

Lists are homogenous, immutable sequences of values of the type `List(a)`. An example of a list of `[1, 2, 3, 4]`. List literals also support the spread syntax `..expr` in any position, with multiple spreads allowed.

For example:

```
xs = [2, 3];
ys = [5, 6];
combined = [1, ..xs, 4, ..ys, 7];

expect combined == [1, 2, 3, 4, 5, 6, 7];
```

Every spread expression must have type `List(a)` matching the same type of every element in the list.

### Lambdas

Functions in Oceanic are anonymous lambdas written with pipe-delimited parameters:

```
# zero-parameter lambda
answer_to_life_the_universe_and_everything = || 42;

# adds a and b together
add = |a, b| a + b;

# adds 1 to n and returns it
inc = |n: Int| n + 1;

# compact curried lambdas (desugars to |x| |y| x + y)
curried_add = |x||y| x + y;
```

Parameters may be any irrefutable pattern, such as `|{ x, y }| x + y`, and can optionally carry a type annotation such as `|x: Int|`, or a polymorphic witness `|f: id|`, covered under Higher-Rank Polymorphism.

### Conditionals & Pattern Matching

Because Oceanic is purely expression-oriented, control flow constructs always produce a value, a conditional such as `if ... then ... else ...` simply desugars to `match cond { True => a, False => b }`. Both branches must unify to the same type or else a compile-time error will be thrown.

This can be used like the following:

```
label = if n > 0 then "positive" else "non-positive";
```

A `match` statement tests a value against an ordered list of pattern arms and evaluates the first matching arm, returning its value.

An example:

```
area = |s| match s {
    Circle(r) => 3.14159 * r * r,
    Rect(w, h) => w * h,
    _ => 0.0,
};
```

### Error Propagation

Oceanic provides special sugared syntax for working with `[Ok(a), Err(e)]` and runtime checks:

- **Try**: A try can be done with the `?` postfix operator, such as in `pat = expr?; rest`. This unwraps `Ok(v)` into `pat` and continues with `rest`, or short-circuits and returns `Err(e)` immediately.

- **Try with error mapping**: This is of the form `pat = expr? mapper; rest` transforms any `Err(e)` via `mapper(e)` (or wraps it in `Tag(e)` if `mapper` is a tag constructor) before returning `Err(...)`.

- **Coalesce**: A coalesce can be done with the `??`  operator, expressions such as `expr ?? fallback` evaluate to `v` if `expr` is `Ok(v)`, otherwise lazily evaluates `fallback`.

- **Assertions**: `expect cond; body` requires `cond : Bool` at compile time and aborts execution at runtime if `cond` evaluates to `False`.

## Patterns

Patterns are the main way to destructure and bind immutable values across `match` statements, bindings, lambda parameters, and `?` error propagation bindings. 

All forms of patterns (shown below) can be nested, but each binding within a pattern must be to a unique identifier (with the value form explained above).

Each pattern falls into two distinct categories:

- **Refutable**: The pattern *may* fail to match a value when attempting to bind to it, for example a list pattern `[xs]` when binding to an empty list will fail.

- **Irrefutable**: The pattern *cannot* fail and will always bind, such as wildcards, normal identifier names, records, etc.

An irrefutable pattern is permitted everywhere, but a refutable pattern is only permitted in a `match`.

The following table illustrates all the patterns in Oceanic:

| Pattern Kind        | Syntax Examples                                     | Scope              |
|---------------------|-----------------------------------------------------|--------------------|
| **Wildcard**        | `_`                                                 | Anywhere           |
| **Identifier**      | `x`, `α`, `変数`                                    | Anywhere           |
| **Operator**        | `(\|>)`, `(∘)`                                      | Bindings & lambdas |
| **Closed record**   | `{}`, `{ x, y }`, `{ x: a, y: b }`                  | Anywhere           |
| **Open record**     | `{ x, ..rest }`, `{ x, .. }`                        | Anywhere           |
| **Tuple**           | `(a, b)`, `((x, y), _)`                             | Anywhere           |
| **Tag**             | `None`, `Some(x)`, `Rect(w, h)`                     | `match` only       |
| **List**            | `[]`, `[x]`, `[h, ..t]`, `[a, ..mid, z]`, `[h, ..]` | `match` only       |
| **Integer literal** | `0`, `42`, `-1`, `0xFF`, `0b1010`                   | `match` only       |
| **String literal**  | `"GET"`, `""`, `"line\n"`                           | `match` only       |

There are no float literal patterns due to the behaviour of float equality. List patterns may contain at most one `..` / `..rest` slice segment.

### Or Patterns

An *or* pattern matches if any alternative succeeds, such as `1 | 2 | 3 => "small"` or `Some(x) | Ok(x) => x`, each alternative in the or pattern must bind the exact same set of identifiers with unifiable types.

### Guards

Patterns can also be guarded, which will only match if the guard succeeds, this is of the form: `pat if cond => body`, the `cond` expression must evaluate to a value of type `Bool`. This is in the scope of `pat`'s bindings.

### Exhaustiveness & Redundancy

Every `match` expression is checked after type inference for exhaustiveness. All unguarded arms, by expanding or-patterns into separate rows must cover every value of the inferred type of the value being `match`-ed against. Guarded arms never contribute to exhaustiveness because their guard may fail at runtime.

Any arm that is completely shadowed by earlier unguarded arms is rejected as unreachable code.

This exhaustiveness applies to:

- **Tag unions**: Without a fallback, a tag match closes the tested values's union to the matched tags. With a fallback, such as with `other => ...` or `_ => ...`, the union stays open and other drops tags handled by unguarded, irrefutable arms for `other`. Closed nested unions are checked exhaustively such as `[Ok(Bool), Err(Int)]`, but open rows such as `[A, ..r]` require a fallback.

- **Records & tuples**: Checked structurally across all mentioned fields, omitted fields in `{ x, .. }` act as `_`. There is no fallback needed once all combinations are covered.

- **Lists**: Matches with a slice pattern `[pre..., ..rest, post...]` are checked across exact lengths and the tail, so e.g. `[]` + `[_, ..rest]` is exhaustive without a fallback. Exact-only list matches require a fallback.

- **Infinite types**: `Int`, `Str`, `Float`, `functions`, open tag rows, and unresolved type variables always require a wildcard or fallback arm.

## Types

### Provided Types

The basic set of types provided to the user by Oceanic are the primitives `Int` (64-bit signed), `Float` (64-bit), `Str`. The `Bool` type is also provided which is a union over the tags `[True, False]`.

Lists are provided and of the type `List(a)` where `a` is some other type. 

Functions are of the type `a -> b` or `(a, b) -> c` for multiple arguments.

Records are of the type `{ x: Int, y: Str }` which is closed, or `{ x: Int, ..r }` where r lacks x is open.

And tags, `Rect(...)`, tag unions `[Ok(a), Err(e)]` which is closed, or `[Ok(a), ..r]` where r lacks `Ok` is open.

### Equirecursive types

Equirecursive types are inferred automatically without explicit declarations. These are subject to a special **tag-guard check**: *Every recursive cycle of types must pass through a tag union*.

This is to prevent some nasty infinite recursive things from happening with types, such as: `|x| x(x)` which would type-check as `(rec t1. t1 -> a) -> a`, infinite records such as `rec t1. { next: t1 }` and accidental type loops, such as `a = List(a)`. 

By forcing a tag union we can ensure a base case on a recursive type construct, enforcing termination in type cycles. An example of this is a linked list:

```
sum = |xs| match xs {
    Nil => 0,
    Cons(head, tail) => head + sum(tail),
};
```

where sum is then of the type:

```
sum : rec t1. [Cons({_0: Int, _1: t1}), Nil] -> Int
```

It can be seen that this will terminate with `Nil`, preventing those nasty infinite recursive types.

### Type Aliases

Typing out a full record type, etc. is painful when you use it a lot, Oceanic provides type aliases to help alleviate this problem.

Type aliases have three distinct forms:

- **Non-parameterised**: such as `type Vec2 = { x: Float, y: Float };`.

- **Parameterised**: such as ` type Result(e, a) = [Ok(a), Err(e)];`.

And higher-kinded aliases such as `type Compose(f, g, a) = { unwrap: f(g(a)) };`. These live in the type world at compile time, where `f` and `g` are type constructors.

### Higher-rank Polymorphism

When writing a lambda, such as `|f| (f(1), f("ok"))`, one will find this fails because lambda parameters are monomorphic, (as explained above), the lambda will then fail because `f` cannot unify both `Int` and `Str` at the same time. In Oceanic, a parameter to a lambda may reference a previously defined polymorphic binding as a witness:

```
# id : forall a. a -> a
id = |x| x;


# `id` acts as a witness giving `f` the type (forall a. a -> a):
# both : (forall a. a -> a) -> {_0: Int, _1: Str}
both = |f: id| (f(1), f("ok"));
```

The rules for this function are that every caller of `both` must supply a function at least as polymorphic as the witness, so passing `|n| n + 1` is not permitted.

### Ad-Hoc Overloading

The built-in function `overload(f1, f2, ...)` combines two or more functions of the same arity whose parameter types are disjoint. Call sites select the matching branch statically or propagate a choice constraint.

```
# dispatch across distinct record shapes
area = overload(
    |{ r }| 3.14159 * r * r,
    |{ w, h }| w * h,
);

# generic callers propagate a choice constraint
# double_area : a -> Float where a in [{r: Float}, {h: Float, w: Float}]
double_area = |s| area(s) * 2.0;

# this will select the appropriate { r: Float } branch
double_area({ r: 1.0 })
```

## Kinds

Oceanic also contains a kind system and higher-kinded types, every type and type constructor has a kind as was shown above.

- `*` represents a concrete type such as `Int`, `Str`, `List(Int)`, and `{ x: Int }`

- Whereas `kind 1` -> `kind 2` is a type constructor, such as `List`, `Result`, and `Compose`

These look like:

```
# concrete type
type Vec2 :: *

# a 2-argument type constructor
type Result(e, a) :: * -> * -> *

# a higher-kinded type constructor that takes other type constructors
type Compose(f, g, a) :: (* -> *) -> (* -> *) -> * -> *
```

Kinds are the "type of types"

### Kind Inferrence & Checking

There is no explicit kind annotations in Oceanic, all of them are inferred from how type parameters are used, leaving any unconstrained parameter to `*`. Any mismatch is rejected at compile time.

The following rules hold for kind inferrence:

- Value annotations must have kind `*`, so `x : List = [1, 2];` is a kind error since `List` has kind `* -> *`.

- In `type` aliases, the right-hand side must produce the kind `*`, and each parameter's kind is inferred from how it is used in the right-hand side. In `Compose`, where the right-hand side is `{ unwrap: f(g(a)) }` we get `f :: * -> *`, `g :: * -> *`, and `a :: *`, applying all these constructors yields `*` so this is valid.

- In `ability` declarations (covered later), the kind of the parameter is inferred across all method signatures, so for example `ability Show(a) = { show : a -> Str }` we get `a :: *`. In `ability Functor(f) = { fmap: (a -> b, f(a)) -> f(b) }` so we get `f :: * -> *`. Using `f` both unapplied and applied in the same ability is rejected.

- In `impl` targets and `where` predicates (also covered later), each target's kind must match the ability's parameter kind. So `impl Functor(Int)` fails because `Int :: *`. `impl Show(List(a)) where Show(a)` succeeds as `a :: *` whereas `impl Show(List(a)) where Functor(a)` fails because `List(a)` constrains `a :: *` while `Functor` expects `a :: * -> *`  

### Partial Application

Note: there is no partial application at the value-layer, instead partial application can be replicated with nested lambdas.

Abilities like `Functor(f)` and `Monad(f)` expect some type constructor `f :: * -> *`, these are simple for `List`, `Maybe` or any 1-parameter type constructor. Oceanic provides partial application for type constructors which take >1 parameter to turn them into `* -> *`. Supplying fewer arguments than the constructor's parameter count leaves the remaining slots open.

```
# type Result(e, a) :: * -> * -> *
type Result(e, a) = [Ok(a), Err(e)]; 

# Result(e) has kind * -> *, leaving the value slot `a` open for Functor (mapping over a):
impl Functor(Result(e)) = {
    fmap: |fn, r| match r { 
        Ok(x) => Ok(fn(x)), 
        Err(err) => Err(err) 
    },
};
```

Placeholder sections can also be used if the parameter is not the last one:

```
# type Outcome(a, e) :: * -> * -> *
type Outcome(a, e) = [Pass(a), Fail(e)];

# `_` leaves the first slot open while fixing `e`, giving Outcome(_, e) :: * -> *:
impl Functor(Outcome(_, e)) = {
    fmap: |fn, o| match o { 
        Pass(x) => Pass(fn(x)), 
        Fail(err) => Fail(err) 
    },
};
```

### Structural Inferrence

Because records and tag unions are structural in Oceanic, a plain record literal like `{ val: 10 }` has no built-in name attached to it. When passed to a higher-kinded function like `Functor.fmap(|n| n + 1, { val: 10 })`, Oceanic matches `{ val: Int }` against in-scope parameterized type aliases (preferring those with a registered impl) to infer `f`.

If two or more aliases share the same structural shape in their type, things go bad and `kaboom!~`.

```
# Two boxes..
type BoxA(a) = { val: a };
type BoxB(a) = { val: a };

# Two impls...
impl Functor(BoxA) = { fmap: |fn, { val }| { val: fn(val) } };
impl Functor(BoxB) = { fmap: |fn, { val }| { val: fn(val) } };

# ambiguous! `{ val: 10 }` matches both BoxA(Int) and BoxB(Int)
Functor.fmap(|n| n + 1, { val: 10 })

# unambiguous! however we can annotate it to fit BoxA!
b : BoxA(Int) = { val: 10 };
Functor.fmap(|n| n + 1, b)
```

## Abilities and Implementations

Abilities provide a way to expect a certain function to exist on a type, such that the type has that *ability*. An ability's identifier is the same as a tag, as discussed above.

An example of an ability that can be used to display a type:

```
ability Show(a) = {
    show_val: a -> Str,
};
```

Any methods that should be used from an ability must be accessed under the qualified name `Ability.method`, so `Show.show_val` here for any implementation.

### Implementations

An implementation of an ability is defined using an `impl` block, these are lexically scoped and can shadow outer `impl`s within a local expression.

An example of a implementation for the above `Show(a)` ability:

```
impl Show(Int) = {
    show_val: |x| text(x)
};
```

`impl` blocks also may be constrained (helpful for type constructors) to require preqrequisite ability constraints:

```
impl Show(List(a)) where Show(a) = {
    show_val: |xs| ...
};
```

Functions using ability methods automatically abstract unresolved constraints into `where Ability(t)` predicates at call time and accept hidden dictionary records at runtime.

## Modules
 
As all Oceanic files are resolved down to a single expression, one can `import` other files as modules, which imports that expression. This `import` mechanism resolves pathss locally to the importing file's directory. Import statements must appear at the top-level.

Each canonical module file is only loaded and evaluated once, which is hoisted into a shared binding. There are no cyclic imports permitted. `import "path.ocean" as m;` binds `m` as the module's namespace identifier, this must be of a value-form identifier. Value exports are accessed via `m.name`, while compile-time exports (type aliases, ability declarations, and impl blocks) are brought into the importer's lexical scope under the `m.` prefix:

```
import "functor.ocean" as f;
{ inc, .. } = f;                  # ordinary value destructuring

type Box(a) = { val: a };

impl f.Functor(Box) = {
    fmap: |fn, { val }| { val: fn(val) },
};

b : Box(Int) = { val: 41 };
m : f.Maybe(Int) = Some(9);

(f.Functor.fmap(inc, b), f.Functor.fmap(inc, m))
```

## Runtime Semantics

Some extra notes about semantics during runtime:

- All function arguments and bindings are evaluated left-to-right before substitution.

- All direct tail-calls in `match`, `if`, and bindings reuse the current stack frame and tail call to prevent stack overflow.

- The `equal` function provides deep value equality on `Int`, `Float`, `Str`, `List`, `{ x: y } (Record)`, and `Tag` types. Comparing closures raises a runtime error.

- `round` uses saturating float-to-int conversion, clamping values outside 64-bit signed `Int` range.

Overflow in `add`, `sub`, `mul`, or `div`, `Int` or `Float` division by zero, negative sqrt, out-of-range byte arguments (`< 0` or `> 255`) to `chr` or `from_bytes`, failed expect, and explicit `crash(msg)` all raise errors.

### Standard Prelude

The standard environment of Oceanic includes:

| Primitive                      | Type                                             | Description                                                            |
|--------------------------------|--------------------------------------------------|------------------------------------------------------------------------|
| `add`, `sub`, `mul`, `div`     | `(Int, Int) -> Int`                              | 64-bit signed integer arithmetic                                       |
| `lt`                           | `(Int, Int) -> Bool`                             | Integer less-than                                                      |
| `fadd`, `fsub`, `fmul`, `fdiv` | `(Float, Float) -> Float`                        | 64-bit floating-point arithmetic                                       |
| `flt`                          | `(Float, Float) -> Bool`                         | Float less-than                                                        |
| `sqrt`, `sin`, `cos`           | `Float -> Float`                                 | Math functions (`sqrt` errors on `< 0.0`)                              |
| `to_float`                     | `Int -> Float`                                   | Convert `Int` to `Float`                                               |
| `round`                        | `Float -> Int`                                   | Round `Float` to nearest `Int` (saturating)                            |
| `text`                         | `Int -> Str`                                     | Format `Int` as decimal string                                         |
| `ftext`                        | `Float -> Str`                                   | Format `Float` as string                                               |
| `concat`                       | `(Str, Str) -> Str`                              | Concatenate two strings                                                |
| `same`                         | `(Str, Str) -> Bool`                             | String equality                                                        |
| `uncons`                       | `Str -> [Empty, Next({ head: Str, tail: Str })]` | Peel first UTF-8 char from a string                                    |
| `bytes`                        | `Str -> List(Int)`                               | Return raw byte values (`0..=255`) of a string                         |
| `chr`                          | `Int -> Str`                                     | Convert a byte (`0..=255`) into a 1-byte string                        |
| `from_bytes`                   | `List(Int) -> Str`                               | Construct a string from byte values (`0..=255`)                        |
| `equal`                        | `(a, a) -> Bool`                                 | Deep structural equality                                               |
| `inspect`                      | `a -> Str`                                       | Render any value to its display representation                         |
| `dbg`                          | `a -> a`                                         | Print `[dbg] <value>` to stderr and return value unchanged             |
| `crash`                        | `Str -> a`                                       | Abort execution with `crash: <msg>`                                    |
| `len`                          | `List(a) -> Int`                                 | Length of a list                                                       |
| `get`                          | `(List(a), Int) -> [Ok(a), Err([OutOfBounds])]`  | Bounds-checked list indexing                                           |
| `push`                         | `(List(a), a) -> List(a)`                        | Return new list with element appended                                  |
| `join_list`                    | `(List(a), List(a)) -> List(a)`                  | Concatenate two lists                                                  |
| `slice`                        | `(List(a), Int, Int) -> List(a)`                 | Returns a sub-list of values between `[start, stop)` clamped to bounds |
| `argv`                         | `() -> List(Str)`                                | Command-line arguments passed to the process (including `argv[0]`)     |

The standard prelude included in all files contains:

```
# identity function
id = |x| x;

# compose two functions f, g into f(g(x))
compose = |f, g| |x| f(g(x));

# inverse of a boolean value
not = |b| match b { True => False, False => True };

# integer equality
eq = |x, y| match lt(x, y) { True => False, False => not(lt(y, x)) };

# floating point equality
#
# WARN: this probably shouldn't be used
feq = |x, y| match flt(x, y) { True => False, False => not(flt(y, x)) };

# if a result is Ok(a), then applies f to the inner a, otherwise
# does nothing and passes on the error
and_then = |result, f| match result {
    Ok(value) => f(value),
    Err(error) => Err(error)
};

# a linked list is either Nil or Cons({head: value, tail: list})
cons = |x, xs| Cons({head: x, tail: xs});

# folds the linked list with the accumulator and step function
fold = |step, acc, xs| match xs {
    Nil => acc,
    Cons({head, tail, ..}) => fold(step, step(acc, head), tail)
};

# reverses a linked list
reverse = |xs| fold(|acc, x| cons(x, acc), Nil, xs);

# maps over the linked list a function f
map = |f, xs| reverse(fold(|acc, x| cons(f(x), acc), Nil, xs));

# filters over a linked list, only keeping elements
# which return True in keep
filter = |keep, xs|
    step = |acc, x| match keep(x) {
        True => cons(x, acc),
        False => acc
    };
    reverse(fold(step, Nil, xs));


# returns a linked list of integers from start to stop, the upper endpoint is excluded.
range = |start, stop|
    go = |i, acc| match lt(start, i) {
        False => acc,
        True =>
            prev = sub(i, 1);
            go(prev, cons(prev, acc))
    };
    go(stop, Nil);

# walks/accumulates with step over all elements of a value-semantic list
list_walk = |xs, acc, step|
    n = len(xs);
    go = |i, cur| if lt(i, n) then
        match get(xs, i) {
            Ok(v) => go(add(i, 1), step(cur, v)),
            Err(_) => cur
        }
    else cur;
    go(0, acc);

# maps over all elements of a value-semantic list
list_map = |xs, f| list_walk(xs, [], |acc, x| push(acc, f(x)));

# filters and only keeps elements in a list if the keep function returns True
list_keep_if = |xs, keep| list_walk(xs, [], |acc, x| if keep(x) then push(acc, x) else acc);

# negates an integer or float, returning `-n`
neg = overload(|n| sub(0, n), |x| fsub(0.0, x));

join = overload(add, concat);

# operator bindings
(+) = overload(add, fadd);
(-) = overload(sub, fsub);
(*) = overload(mul, fmul);
(/) = overload(div, fdiv);
(%) = |x, y| sub(x, mul(div(x, y), y));
(<) = overload(lt, flt);
(>) = |x, y| y < x;
(<=) = |x, y| not(y < x);
(>=) = |x, y| not(x < y);
(==) = equal;
(!=) = |x, y| not(x == y);
(&&) = |x, y| match x { True => y, False => x };
(||) = |x, y| match x { True => x, False => y };

(++) = concat;
(::) = cons;
(>>) = |f, g| compose(g, f);
(>=>) = |f, g| |x| and_then(f(x), g);
(|>) = |x, f| f(x);
```