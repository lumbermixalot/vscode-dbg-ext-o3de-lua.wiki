Welcome to the vscode-dbg-ext-o3de-lua wiki!

# A Very important message for the best user experience. (Optional, yet highly convenient)
In the O3DE Editor, `Entity Inspector` panel, there's a very useful button(
![image](https://user-images.githubusercontent.com/55470327/227792302-f0253c3b-e969-42a6-9ff0-e476c31b31a3.png)
) in all Lua Script components:  
See bottom right corner of this picture for its usual location:  
![image](https://user-images.githubusercontent.com/55470327/227792271-ac6553a9-7c74-46a3-b141-86a19957c4de.png)  
This button, by default, opens the Lua file with LuaIDE.exe, which is the default Lua Debugger that comes with O3DE.  
  
You can customize what debugger to use when clicking this very same button(![image](https://user-images.githubusercontent.com/55470327/227792302-f0253c3b-e969-42a6-9ff0-e476c31b31a3.png)) by specifying a URI in the registry key: `O3DE/Lua/Debugger/Uri`.  
This means that as long as your custom Lua debugger is setup in your computer to wake up when the OS opens said URI then you'll be able to bypass LuaIDE.exe. In particular the URI for this VSCode debugger extension is: `vscode://lumbermixalot.o3de-lua-debug/debug?`.  
For a complete example, this how I customized my \<GAME\>/Registry/\<game\>.setreg:  
```json
{
    "O3DE": {
        "ActionManager": {
            "EnableNewActionManager": false
        },
        "Lua": {
            "Debugger" : {
                "Uri": "vscode://lumbermixalot.o3de-lua-debug/debug?" 
            }
        }
    }
}
``` 
Thanks to this one-time configuration on my game project, I don't need any other particular setting to use this Lua debugger extension.  
This registry key is optional to configure, and if you don't desire to do so, then continue reading...

* For end user documentation on advanced settings for this extension:  
[[Advanced Settings For This Extension|Advanced-Settings-For-This-Extension]]

* For developers, curious how this extension works:  
[[Developer's Guide|Developer's-Guide]]

