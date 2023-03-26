There are two main parameters you can configure for this extension:
* **gameProjectPath**: Absolute path to the game project root directory. This is optional, because if Lua scripts are open in the O3DE Editor using the Script Component open button, the game project path will be provided in the URI. This is only necessary when manually opening Lua scripts. Default is "".
* **tcpListenPort**: Tcp port where this extension will listen for debugging connection requests coming from the O3DE Editor. Defaults to 6777.
  
You can define the global values of those two parameters in the VSCode Settings for this extension, or you can customize both parameters in `.vscode/launch.json`.  

## Advanced Settings
The VSCode Settings for this extension can be configured just like any other extension. Open the Settings window in VSCode with `Ctrl+,`.  
Use the `O3DE` Keyword in the search and you may find these results:  
![image](https://user-images.githubusercontent.com/55470327/227791705-2dfc626b-5529-415e-a01b-03511b715f31.png)
  
## .vscode/launch.json
Per VSCode standards, when you click `Run and Debug (Ctrl+Shift+D)` for the first time on an open folder, VSCode will offer to create a `launch.json` file. This extension provides a template called `Default O3DE Lua Debugger configuration`. Please select this template as your starting point, and modify the `gameProjectPath` and/or `tcpListenPort` as needed. The values in `launch.json` override the values defined in the global user Settings mentioned above.
  
 