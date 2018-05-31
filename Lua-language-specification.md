# Lua language specification

Translated via Google Translate from https://github.com/k0204/LuaIde/wiki/Lua%E8%AF%AD%E8%A8%80%E8%A7%84%E8%8C%83

## Mandatory specification
```
1. File naming using Pascal naming example: BaseView guarantees that the file name is unique throughout the project
2. The global variable G_XXXX mode
3. The event is layered with constants
4 enumeration value with the constant layered formulation
5. Comments Codes above 10 lines or above two parameters or circle complexity above 2 must be written
6. When the variable accesses the value of the external access variable, avoid using the variable directly to get set and prefixing the variable with the get set prefix and capitalizing the variable name.
7.Svn submission needs to be divided into functions and cannot submit multiple functions at one time
8. If the file is a class, ensure that the class name and file name are the same
9. Member variable declaration must be declared in the ctor method
10. Unified log interface
11. Try to remove meaningless print when submitting code
12. The variable naming rules are named using the small hump method
13. function declaration function name using camel nomenclature
```

## Recommended specifications

```
1. If the number of lines in a function is too long, then you need to consider whether it can be split into multiple functions.
2. method returns do not recommend returning multiple values
3. Avoid using local item1, item2 = 1,2 This method can separate writing as much as possible
4. The global variable uses a global variable that is read many times and should be extracted and placed in a local variable
```
