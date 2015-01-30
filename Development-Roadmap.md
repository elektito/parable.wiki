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

 - **Reading:** The textutal form of the program is read and converted into an expressions (either atoms or s-expressions).

 - **Transforming:** Top-level forms of the program are read and transformed into a single form which is a function call.

 - **Evaluation:** The single form which was constructed in the previous stages is evaluated.

# Roadmap

In order to have a functional and usable Lisp system, the following should be implemented. These are expected to be implemented in the given order, although re-ordering is allowed if it makes implementation easier.

 - **Destructuring argument lists.** These make writing certain features, like the `cond` macro possible

 - **`&rest` argument.** If the last argument of an argument list is `&rest`, it captures the rest of the argument list from that point on as a list.

 - **backquote.** Must be implemented as a macro

Reader
Loader/Transformer
Interpreter/Compiler

Roadmap:
 - destructuring argument lists (useful for macros like cond)
 - &rest argument (needed for cond)
 - backquote: needed for usable macros
 - transformer needed for stdlib: reads a file, parses all the top-level forms in it. Each form is passed to the proper processor function (defun, defmacro, deforeign, etc)
 - foreign function calls.
 - stdlib: a collection of useful functions and macros (cond, null, +, etc).
 - runner: receives a collection of files. transforms them into one, and runs one function.
 - type system



lambdas should let multiple forms the last of which is returned. this is useful is we want to add foreign function calls which might have side effects.

stdlib features: list, cond, null, len (works for strings and lists)