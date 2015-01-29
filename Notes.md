Self-Evaluating Objects
=======================

Objects that are neither an atom or a cons, in classical Lisp. They evaluate to themselves. These include numeric and string literals. Common Lisp has other self-evaluating elements (though they are not self-evaluating objects, per the standard). Among these are nil(or its equivalent form, the empty list), the symbol t and keywords (symbols that begin with a colon) are among them.

# What we need to decide?

1. Do we want to keep "cons" as a building block, or should we replace it with list?

2. Do we want to add the special symbol nil as an equivalent to the empty list?

3. Do we want to make the symbol t, a special self-evaluating form?

4. Do we want to add keywords?

5. Do we want to make numbers and string literals, "self-evaluating objects" or should they be just literals --a textual representation of numeric and string objects (or are these two the same things?).

One other thing is that the empty list is considered an atom in CL? Do we want to keep it that way. Notice that if you think about () as a list, its seems illogical to consider it an atom. But in CL, there is no lists, only conses which together with the special atom (), can be used as lists. If we decide to ditch conses and replace them with lists, then it is not logical to keep () as an atom.