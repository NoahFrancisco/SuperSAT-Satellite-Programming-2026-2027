# SuperSAT Programming Guidelines

## Python

### Rules:
1. Set a defined upper bound for loops (this is primarily for programs running in space, infinite loops on ground-based systems are allowed)
2. Assign functions a specific purpose (each function should only do one thing)
3. Define variables at the smallest possible level of scope
4. Only make variables mutable if necessary
5. Do NOT abbreviate variable names (even with long variable names)
6. Make control flow readable (don't use recursion and limit nesting less than four levels)
7. Test all functions extensively that have a return type
8. All independently executed scripts must use the following:
   
```
if __name__ == "__main__":
  Main()
```

### Style Guide:
1. Use camel case for mutable variables (ex: thisIsAMutableVariable)
2. Use pascal case for external functions and classes (ex: ThisIsAFunctionOrClass)
3. Use two underscores followed by snake case for internal functions (ex: __this_is_an_internal_function)
4. Use screaming snake case for constant variables (ex: THIS_IS_A_CONST_VARIABLE)

### Script Information Template:
Every Python script should start with the following information at the start (top) of the file to ensure organized collaboration.

```
"""
====================================================================================================
Filename: <Filename.py>
Date Created: MM/DD/YYYY
Last Modified: MM/DD/YYYY
Description: This is an example description. It should explain the primary functions of the program.
====================================================================================================
"""
```
