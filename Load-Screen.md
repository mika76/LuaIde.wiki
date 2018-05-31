Translated via Google Translate from https://www.jianshu.com/p/f850e5276977

# How to set luaide debug configuration
1. Click on the gear button in the lower left corner of the vscode, and then click on Settings will pop up the configuration file
    ![Settings button](https://upload-images.jianshu.io/upload_images/5576301-73e5b7be95629c6b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/175)
2. Setup is divided into
    1. User Settings
    1. Work Area Settings
    1. Folder Settings
3. Enter luaide in the search bar to list all configurations in luaide
    ![Search configuration](https://upload-images.jianshu.io/upload_images/5576301-a3a4e9c2f80ddcee.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/700)

# The following is a list of more complex configurations
## luaTemplatesDir
LuaIde's built-in custom template features
![Set LuaIde template path](https://upload-images.jianshu.io/upload_images/5576301-9ac941c8fea005b2.gif?imageMogr2/auto-orient/strip%7CimageView2/2/w/700)

LuaIde will create `FileTemplates` and `FunTemplate` after setting the path
`FileTemplates * File Templates * Customizable file templates for creating multiple files`
The following figure shows the creation and use of a template file
![Template file creation](https://upload-images.jianshu.io/upload_images/5576301-e53c25234ccaaf3e.gif?imageMogr2/auto-orient/strip%7CimageView2/2/w/700)

FunTemplate method template (built-in template can modify the content can not modify the file name)
The following figure shows the template method modification and use. Note that you need to restart vscode after modifying the method template.
![Template method using](https://upload-images.jianshu.io/upload_images/5576301-741685a6ca9a3d01.gif?imageMogr2/auto-orient/strip%7CimageView2/2/w/700)

# MacroList macro settings
> Customizable macros for use with luaTemplatesDir

LuaIde built-in macros do not override

1. `{time}` creation time
2. `{moduleName}` module name
3. `{functionName}` method name
4. `{param}` method parameter replacement
5. `{paramdesc}` Method Parameter Comment Replacement

The following figure shows the macro definition added and used
![Add and use macros](https://upload-images.jianshu.io/upload_images/5576301-c048b3e041b74e3f.gif?imageMogr2/auto-orient/strip%7CimageView2/2/w/700)

# scriptRoots settings
Use the path to LuaIde to check the basis of require @-return [xxx.xxx] etc. In order to be able to get better tips, be sure to fill in the parameters and fill in the correct
![Set the folder path](https://upload-images.jianshu.io/upload_images/5576301-4fe76486def53af4.gif?imageMogr2/auto-orient/strip%7CimageView2/2/w/700)

**apiType:** cocos untiy hint library library type default is none need to set by project, multiple projects use different api Please set in workspace settings

**requireFunNames:** lua require method, fill in the method name after this configuration, luaide will configure the method name as require prompt resolution, note that only support single function requireEx () end does not support function xxx.require () end

![Extension method](https://upload-images.jianshu.io/upload_images/5576301-de06bc5274a41416.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/502)

![](https://upload-images.jianshu.io/upload_images/5576301-fbe2b199a561b1d3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/700)

Luaide will be the best lua development tool!

[https://www.jianshu.com/p/f850e5276977](Appreciate Support)