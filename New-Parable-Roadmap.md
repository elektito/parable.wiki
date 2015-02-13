Rationale
=========

As of this [moment](https://github.com/elektito/parable/tree/368574f6e9bc76e49f8f9cdbef574aceae77ae8d), we have a functional, though not very useful implementation of Parable. From what we have learned so far, we can produce a more solid definition of what Parable is supposed to be. This will be the intent of this document.

The Language
============

 - Parable is a Lisp-1; there is only one namespace for all kinds of names.
 - Parable has first-class and anonymous functions and macros.
 - Parable core types are: bool, number, string, character, symbol, function, macro, list, map and error.
 - Parble core operators provide ways of manipulating these types.
 - There is no cons type. We have only lists.

Types
=====

 - **symbol**: Are both names and values. Symbols that begin with a colon are called keywords and are self-evaluating.
 - **number**. `12`, `-11`, `+14`, `19.1`, `1.4e-8`.
 - **character**: `\x`, `\space`
 - **string**: `"foo"`, `""`.
 - **bool**: `#t` and `#f`.
 - **list**: `()`, `(x y z)`.
 - **function**: `(fn (params) body)`
 - **macro**: `(mac (params) body)`
 - **map**: No idea yet as to how maps are best represented but they are a very important data structure.

The Implementation
==================

Parable is currently an interpreter written in Python, though I hope it will become a self-hosting compiler one day.