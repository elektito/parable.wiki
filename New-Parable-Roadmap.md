Rationale
=========

As of this [moment](https://github.com/elektito/parable/tree/368574f6e9bc76e49f8f9cdbef574aceae77ae8d), we have a functional, though not very useful implementation of Parable. From what we have learned so far, we can produce a more solid definition of what Parable is supposed to be. This will be the intent of this document.

The Language
============

 - Parable is a Lisp-1; there is only one namespace for all kinds of names.
 - Parable has first-class and anonymous functions and macros.
 - Parable core types are: bool, integer, float, string, character, symbol, function, macro, list, map and error.
 - Parble core operators provide ways of manipulating these types.
 - There is no cons type. We have only lists.

Types
=====

 - **symbol**: are both names and values. Symbols that begin with a colon are called keywords and are self-evaluating.
 - **integer**. `12`, `-11`, `+14`
 - **float**. `19.1`, `1.4e-8`.
 - **character**: `\x`, `\space`
 - **string**: `"foo"`, `""`.
 - **bool**: `#t` and `#f`.
 - **errors**: are created by the `error` primitive: `(error type & attrs)`.
 - **list**: `()`, `(x y z)`.
 - **function**: `(fn (params) body)`
 - **macro**: `(mac (params) body)`
 - **map**: No idea yet as to how maps are best represented but they are a very important data structure.

Forms
=====

Forms are the building blocks of a Parable program and are one of these:

 - An atom
 - A primitive.
 - A function call.
 - A macro call.
 - A lookup.

Atoms
=====

 - Integers, floats, strings and character literals are self-evaluating.
 - The special symbols `#f` and `#t` are considered the literal representations of falsity and truth and evaluate to themselves.
 - Forms consisting of a single symbol are considered variables and evaluate to the value bound to the symbol in the current environment.
 - Symbols chained with colons, like in `foo:bar:buz` chain functions or keys/indices.

Primitives
==========

 - `(quote form)`
   Evaluates to `form`, unevaluated.

 - `(if condition then else)`
   `condition` is evaluated:
   + If it evaluates to `#t`, `then` is evaluated and returned.
   + If it evaluates to `#f`, `else` is evaluated and returned.
   + If it evaluates to an error, that error is returned.
   + If it evaluates to any other value, an `(error :value-error)` is returned.

 - `(eq v u)`
   `v` and `u` are evaluated:
   + If either `v` or `u` evaluates to an error, that error is returned.
   + If both `v` and `u` evaluate to an error, either might be returned.
   + If `v` and `u` are not both symbols returns `(error :type-error)`.
   + If `v` and `u` both evaluate to the same symbol, `#t` is returned.
   + Otherwise, `#f` is returned.

 - `(first lst)`
   `lst` is evaluated:
   + If it evaluates to an error, that error is returned.
   + If it evaluates to something other than a list, `(error :type-error)` is returned.
   + If it evaluates to an empty list, `(error :value-error)` is returned.
   + Otherwise, the first element of the list is returned.

 - `(rest lst)`
   `lst` is evaluated:
   + If lst evaluates to an error, that error is returned.
   + If it evaluates to something other than a list, `(error :type-error)` is returned.
   + If evaluates to an empty list, an empty list is returned.
   + Otherwise, a list is returned which is identical to `lst` without the first element.

 - `(prep value lst)`
   + If either value or lst evaluates to an error, that error is returned.
   + If both value and lst evaluate to errors, either one might be returned.
   + If lst does not evaluate to a list, `(error :type-error)` is returned.
   + Returns a new list which is identical to lst with value prepended to it as the first element.

 - `(fn (params) body)`
   Creates a function. `params` is the list of function parameters. Function parameters are all symbols. If the last parameter is preceded with a symbol `&`, it accepts zero or more arguments and receives them as a list. `body` is a single form which is evaluated (with the passed arguments bound to function parameters) and its result is returned as the result of the function call.

 - `(mac (params) body)` creates a macro. The definition is similar to a function, except that the argument list is destructuring.

 - `(apply func args)` applies the given args (a list) to the given function; i.e. the function will be called with the items of the list as arguments.

 - `(error type & attrs)`
   Creates an error. `type` must evaluate to a symbol which denotes the type of the error. `attrs` are any number of attributes that will be attached as is to the error (an association list is a good option). A traceback to the current place in the call stack is also attached to the error object. If `type` is not a symbol or is not present, an error of type `:type-error` is returned.

 - `(error-hold form)`: returns a list of two values `(is-error boxed-error)`. The first value, `is-error` is a boolean which determines whether `form` evaluated to an error or not. The second value, `boxed-error`, is the error converted to a list, the first item of which being the symbol `error`, the second the error type, and after those come the error attributes.

 - `(error-type form)`
   Returns the type of an error. `form` must evaluate to an error, or a list like those returned by the `error-hold` form. If `form` is neither, `:type-error` is returned. If no form or more than one is specified, `:arg-error` is returned.

 - `(error-attrs form)`
   Returns the attributes attached to the error. `form` must evaluate to an error, or a list like those returned by the `error-hold` form. If `form` is neither, `:type-error` is returned. If no form or more than one is specified, `:arg-error` is returned.

 - `(type value)` returns the type of the given value as a symbol: `symbol`, `bool`, `int`, `float`, `char`, `string`, `list`, `map`.

 - `(coerce value type)` converts the given value to the type specified by a symbol (the same symbols returned by the `type` primitive must be used). If `type` is invalid or the conversion is not possible, `(error :coercion-error)` is returned.

 - `(iadd n1 n2)`
 - `(ineg n)`
 - `(imul n1 n2)`
 - `(idiv n1 n2)`
 - `(imod n1 n2)`
 - `(ilt n1 n2)`: compares n1 and n2; returns `#t` if n1 < n2, `#f` otherwise.
 - `(ieq n1 n2)`
 - `(igt n1 n2)`
 - `(fadd n1 n2)`
 - `(fneg n)`
 - `(fmul n1 n2)`
 - `(fdiv n1 n2)`
 - `(fmod n1 n2)`
 - `(flt n1 n2)`: compares n1 and n2; returns `#t` if n1 < n2, `#f` otherwise.
 - `(feq n1 n2)`
 - `(fgt n1 n2)`
 - `(scat str1 str2)`
 - `(sslice str idx len)`: similar to Python: `str[idx:idx+len]`
 - `(slen str)`
 - `(do form1 form2 ... formn)`: evaluates all forms sequentially and returns the value of the last one if neither evaluates to an error. If any of the forms evaluates to an error, the rest are not evaluated anymore and that error is returned.

Function Calls
==============

A form `(func x1 ... xn)` in which func evaluates to a function and there is zero or more xjs, is a function call. x1 through xj are evaluated and passed as the function arguments. If func evalutes to an error that error is returned. If an xj evaluates to an error that error is returned. If more than one evaluates to an error, either might be returned.

Macro Calls
===========

A form `(mac x1 ... xn)` in which macro evaluates to a macro and there is zero or more xjs, is a macro call. The arguments are passed to the macro without being evaluated and the result is evaluated again.

Key/Index Lookups
=================

A form `(key value)` is a lookup. If value evaluates to a list, key must be an integer and looks up for that index in the list. If value evaluates to a map, key is any hashable type and is looked up in the map. The result of the lookup is result of evaluation.

Standard Library
================

Parable is a small language at its core so it needs a good number of library functions and macros to be useful. Some planned items follow:

 - backquote
 - null?
 - atom?
 - list?
 - string?
 - integer?
 - float?
 - character?
 - symbol?
 - function?
 - macro?
 - `(+ & args)`: works with any number of integers, floats, strings, characters and lists.
   + If arguments are of the same type, an error of type `:type-error` is returned.
   + If any of the arguments are errors, one of them is returned.
   + If no arguments are passed, `0` is returned.
   + If integers and floats are passed, their sum is returned (if at least one float is present, a float is returned, otherwise the result is an integer).
   + If strings are passed, the concatenation of them is returned.
   + If characters are passed, a string of them is returned.
 - string: takes any number of arguments and mashes them into one string. For example, `(string 99 " bottles of " 'bee \r)` results to "99 bottles of beer" (taken from Arc).
 - `(assert form)`: is a function that returns `#t` if `form` evaluates to `#t`, otherwise returns an error of type `:assert-error`.
 - `(assoc item alist)` returns the first occurrence of item in the given association list. An association list is not defined like in Common Lisp; instead of `((key1 value1) (key2 value2) ... (keyn valuen))` we'll use the simpler form `(key1 value1 key2 value2 ... keyn valuen)`.

The Implementation
==================

Parable is currently an interpreter written in Python, though I hope it will become a self-hosting compiler one day.

Future
======

A module system will probably prove very useful both as a way of modularizing code and a method of preventing name clashes.