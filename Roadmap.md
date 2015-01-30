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