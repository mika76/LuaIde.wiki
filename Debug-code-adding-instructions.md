Translated via Google Translate from https://github.com/k0204/LuaIde/wiki/%E8%B0%83%E8%AF%95%E4%BB%A3%E7%A0%81%E6%B7%BB%E5%8A%A0%E8%AF%B4%E6%98%8E

# LuaDebug code to add documentation
**Debugging in LuaIde requires manual addition of debugging code**

1. Download `LuaDebug.lua`
[Github](https://github.com/mika76/LuaIde) Lua directory for the latest debugging code

# Debug code addition
```
Local breakInfoFun,xpcallFun = require("LuaDebug")("localhost", 7003)
Explanation:
    1. IP address You can use localhost remote debugging or the mobile device debugging is the need to enter the specific ip when the machine debugging
For example: 192.168.0.101
Note: Make sure the debugger and runtime are in the same network segment during remote debugging
    2. Port Port LuaIde Port 7003 in default configuration Changes can be made if necessary Make sure the debugger configures ports and calls
The port of code can be unified
    3. BreakInfoFun luaIde breakpoint refresh function in time, need to call in the timer function to ensure that the breakpoint can be timely
Send to lua client
    4. xpcallFun program exception listener function, used to debug the error code when the program exception
```

# Engine Differentiation Code

1. Cocos2dx 2.x version
    1. Breakpoint timer added
    ```
    CCDirector:sharedDirector():getScheduler():scheduleScriptFunc(breakInfoFun, 0.3, false)
    ```

    2. Program exception monitoring
    ```
    Function G__TRACKBACK(errorMessage)
    debugXpCall();
    Print("----------------------------------------")
    Local msg = debug.traceback(errorMessage, 3)
    Print(msg)
    Print("----------------------------------------")
    End
    Local status, msg = xpcall(main, G__TRACKBACK)
    ```

1. Cocos2dx 3.x version

    1. Breakpoint timer added
    ```
    cc.Director:getInstance():getScheduler():scheduleScriptFunc(breakInfoFun, 0.3, false)
    ```
    1. Program exception monitoring
    ```
    Function G__TRACKBACK(errorMessage)
    debugXpCall();
    Print("----------------------------------------")
    Local msg = debug.traceback(errorMessage, 3)
    Print(msg)
    Print("----------------------------------------")
    End
    Local status, msg = xpcall(main, G__TRACKBACK)
    ```

1. Unity-ulua

    1. Breakpoint timer added
    ```
    Local time = Timer.New(function() breakInfoFun() end, 1, -1, false) time:Start()
    ```

    1. Program exception monitoring
    > Due to my unfamiliarity with unity lua, I haven’t found a way yet. If you know someone, please let me know how to do it.