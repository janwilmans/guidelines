# Dealing with existing code

Dealing with existing code can be a challenge on its own. How can you fix or extend code you do not really understand?

## understanding existing code

To start to understand code one approach to consider is to refactor it!

- move declarations of variables to where they are used first
- initialize all variables at declaration
- make variables `const` if possible
- if the initialization of a variable is the result of multiple statements, consider moving this code into a function.
- create lambdas's to group pieces of code you understand and can now give a name, preferably a verb to express what it is doing.
- rename variables that do not have descriptive names, change the name as soon as you think "aha, but it is really X".
- prefer the most fitting tool for the job (unique_ptr instead of shared_ptr, lock_guard instead of unique_lock, etc)
- Use braces and indentation to express code flow
- remove dead code such as unreferenced variables
- remove comments that do not add value
- add [[nodiscard]]
- change deeply nested code to fail early and factor out functions, the happy path is left-aligned
- move repeated code into function, or keep the result in a wider scope.
- add documentation to API functions once you understand them, for public APIs

to be continued...

## references
- [Code: Align the happy path to the left edge](https://medium.com/@matryer/line-of-sight-in-code-186dd7cdea88)
- https://blog.codinghorror.com/flattening-arrow-code/
