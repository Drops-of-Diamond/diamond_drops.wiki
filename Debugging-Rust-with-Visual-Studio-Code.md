* Install [VS Code](https://code.visualstudio.com/download)
* Follow [this blog post](https://medium.com/@royalstream/rust-development-using-vs-code-on-os-x-debugging-included-bc10c9863777) to setup debugging with breakpoints using LLDB in VS Code.
* Troubleshoot [by following these steps](https://medium.com/@ltfschoen/im-using-macos-10-12-861c8211006) 
* Example Debug Config file **Diamond-drops/.vscode/launch.json**
```
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "lldb",
      "request": "launch",
      "name": "LLDB Debug - Program - Diamond Drops",
      "program": "${workspaceFolder}/target/debug/diamond_drops",
      "args": "-mode b",
      "cwd": "${workspaceFolder}",
      "terminal": "integrated"
    }
  ]
}
```