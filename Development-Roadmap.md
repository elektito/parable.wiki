# Overview

This document outlines the development roadmap of Parable Lisp system.

# Characteristics

These are the fundamental characteristics of Parable:

 - Parable is a Lisp-1; i.e. there is only one namespace in which all the names exist, whether they belong to variables, functions, macros, etc.

 - Parable has non-hygienic (Common Lisp style) macros.

 - Parable has first-class macros. Parable macros in their most primitive form are declared as anonymous (like lambdas for functions).

 - Macros, functions and other entities, in their fundamental form, do not have names. Names belong to an _environment_, which is a mapping between names and values.

 - Lists are the fundamental data structures, not conses. This has some implications:

   + The empty list (nil) is not an atom. In Common Lisp, nil is an atom because it is not a list, but a special value that, when put in the cdr cell of a cons, denotes the end of a list.

   + Nil is not self-evaluating; Like all lists, it must be quoted.

   + The first cell of a list is called "first" not "car" and the remaining part is "rest" not "cdr". Combinations of first and rest have names like frest, rfirst, frfirst, frrest, etc.

   + Instead of a cons primitive, Parable has a prep function which prepends an item to a list.

# Program Execution Stages

A Parable program passes through these stages in order to run:

 - **Reading:** The textual form of the program is read and converted into an expressions (either atoms or s-expressions).

 - **Evaluation:** The single form which was constructed in the previous stages is evaluated.

These stages are normally evoked through a **loader**. The loader receives a number of .lisp files and a form to evaluate. It then performs the following:

 - All top-level forms are read and macro-expanded. These must become `define` forms: `(define name value)`. `value` is then evaluated and added to the environment under the given `name` (must be a symbol).

 - Each top-level form is macro-expanded and evaluated with the previously loaded forms in the environment.

 - The given form is evaluated with the environment constructed from the `define` forms.

# Roadmap

In order to have a functional and usable Lisp system, the following should be implemented. These are expected to be implemented in the given order, although re-ordering is allowed if it makes implementation easier.

 - **Destructuring argument lists.** These make writing certain macros, like `cond`, easier.

 - **`&rest` arguments.** If the last argument of an argument list is preceded with `&rest`, it captures the rest of the argument list from that point on as a list. This must work in sublists in destructuring argument lists, too.

 - **backquote.** It can be implemented as a macro and makes writing other macros a lot easier. The reader should also be extended to accept the shorthand forms of backquote (backtick character), unquote (`,`) and (`,@`).

 - **Loader.** Reads all the top-level forms in one or more files, macro-expands them, and if they become `define` forms are added to the environment.

 - **Foreign Function Interface.** Among the top level forms which the transformer translates, are foreign function declarations. These are transformed into functions with _foreign function call primitives_ in their bodies.

 - **Standard Library.** As many utility functions and macros which help in developing programs with Lisp system. These include functions and macros like these:

   + list: a function that constructs a list from its arguments.
   + null: returns true if its argument is an empty list, false otherwise.
   + cond: like Common Lisp cond.
   + len: returns the length of the given list (and perhaps works on strings, too; we need a way of querying the type of an object or a way of overloading functions).
   + string manipulation functions: like + (or append), split, substr, etc.
   + integer operators: +, -, etc.
   + list manipulation functions: sublist, combinations of first and rest, concatenate (or +), etc.
   + let and let* and labels: like in Common Lisp.
   + first, second, third, etc.
   + first and rest combinations (some will be the same as second, third, etc.).
   + map, mapf (like Common Lisp mapcar), reduce and other higher-order functions.

# Possible extensions

We might want to add these features, too.

 - A method of querying types of objects.
 - We might want to let lambda (and macro?) bodies to have multiple forms (the value of the last one is returned). This does not make sense in a purely functional environment, but with side effects (which can become possible through the foreign function interface, it might become useful.
 - Using integers as a function that can be called with a list (or a string?) and returns an element of that list (or string?).