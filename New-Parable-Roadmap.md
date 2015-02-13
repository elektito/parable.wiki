Rationale
=========

As of 368574f6e9, we have a functional, though not very useful implementation of Parable. From what we have learned so far, we can produce a more solid definition of what Parable is supposed to be. This will be the intent of this document.

The Language
============

 - Parable is a Lisp-1; there is only one namespace for all kinds of names.
 - Parable has first-class and anonymous functions and macros.
 - Parable core types are: bool, number, string, character, symbol, function, macro, list, map and error.
 - Parble core operators provide ways of manipulating these types.
 - There is no cons type. We have only lists.

The Implementation
==================

Parable is currently an interpreter written in Python, though I hope it will become a self-hosting compiler one day.