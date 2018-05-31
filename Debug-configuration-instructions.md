# Debugger configuration instructions

Translated via Google Translate from https://github.com/k0204/LuaIde/wiki/%E8%B0%83%E8%AF%95%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E

1. Types of

    1. Launch can directly start the running program (temporary support cocos unity can not get running game api)
    1. Attach remote debugging support cocos unity

1. Parameter Description

    1. **scriptRoots** "luaide.scriptRoots": [ "E:/xxx/xx/scripts" ]
    1. **runtimeType** runtime type ("Lua51", "Cocos2", "Cocos3", "Unity") only supports these 4 types at this stage
    1. **host** debugger address (Lua51 built-in only)
    1. **port** debugger port
    1. **mainFile** The lua file name started by mainFile ("Lua51" and the cocos program that supports code redirection is valid) (launch) Available
    1. **localRoot** working directory (used to start running the program for redirection) if the program can not be redirected also need to fill in the -codir medium for the command line -workdir (launch) available
    1. **exePath** running program address (launch) available
        1. **Win** E:\\game\\game.exe
        1. **Mac** Users/k0204/Desktop/quickv3/quickv3 Mac.app/Contents/MacOS/quickv3 Mac
    1. **printType** "print print mode 1 console and system output, 2 console output, 3 system output"

1. Built-in debugging
    > Vscode F5 pop-up selection environment -> Select LuaDebug choice will create a launch.json

    1. **Lua51** is used to run the current code in time (win supports follow-up support for mac)
    1. **Cocos2-launch** starts cocos direct debugging (win, mac)
    1. **COCOS (remote debugging)** cocos remote debugging need to start debugging F5 then open the client (win, mac)
    1. **Unity-ulua** is used to debug the unity-ulua program. F5 is required to start debugging. Then open the client (win, mac)