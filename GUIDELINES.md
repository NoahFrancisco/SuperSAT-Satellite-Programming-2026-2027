# SuperSAT Programming Guidelines

## Python

### Rules:
1. Set a defined upper bound for loops
2. Assign functions a specific purpose (each function should only do one thing)
3. Define variables at the smallest possible level of scope
4. Only make variables mutable if neccessary
5. Do NOT abbreviate variable names (even with long variable names)
6. Make control flow readable (don't use recursion and limit nesting less than four levels)
7. Test all functions extensively that have a return type

### Style Guide:
1. Use camel case for mutable variables (ex: thisIsAMutableVariable)
2. Use pascal case for external functions and classes (ex: ThisIsAFunctionOrClass)
3. Use two underscores followed by snake case for internal functions (ex: __this_is_an_internal_function)
4. Use screaming snake case for constant variables (ex: THIS_IS_A_CONST_VARIABLE)