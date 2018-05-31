Translated via Google Translate from https://github.com/k0204/LuaIde/wiki/%E5%AE%89%E8%A3%85

# 1. How to get LuaIde
1. Download Visual Studio Code (vscode)
1. Plug Center Search luaide (Author: kangping)

# 2. How to use
Drag the script folder into the vscode

# 3.luaIde Configuration LuaIde Configuration

1. **'luaide.macroList'**: [] macro variable declares some custom configurations that you need (for use with template files)

```
"luaide.macroList":[
{
"name": "company",
"value": "Personal"
},
{
"name": "author",
`"value": "k0204"``
}
],
```

2. **"luaide.luaTemplatesDir"**: "E:\vscode\luaIde\Template", used to store various templates Luaide will automatically copy the **FunTemplate** after setting the path luaide The built-in templates can be modified and **FileTemplates** are used to store various customized template files ([Template File](https://github.com/mika76/LuaIde/blob/master/Template/FileTemplates/TestTemplate.lua))

3. **"luaide.luaOperatorCheck"**: false Checks whether the operation symbol in the code is correct. If the operator is overloaded, it needs to be set to false.

4. **"luaide.luaFunArgCheck"**: false Checks whether the method arguments are the same, such as **text(arg1,arg1)** If true, the same parameter name will be reported as an error in the method, false will be ignored

# 4. Commands and Shortcuts
1. Convert to uppercase CTRL+L CTRL+U
1. Convert to lowercase CTRL+L CTRL+L
1. Create module method CTRL+L CTRL+M
1. Create Method CTRL+L CTRL+F
1. Create Template File CTRL+L CTRL+T
1. Execute lua to load lua string CTRL+L CTRL+E