* Install [VS Code](https://code.visualstudio.com/download)
* (Not recommended for non-Mac OSs) Follow [this blog post](https://medium.com/@royalstream/rust-development-using-vs-code-on-os-x-debugging-included-bc10c9863777) to setup debugging with breakpoints using LLDB in VS Code.
* (Not recommended as using RLS and Native Debug with the below launch.json should be simpler). Troubleshoot [by following these steps](https://medium.com/@ltfschoen/im-using-macos-10-12-861c8211006) 
* Example Debug Config file **Diamond-drops/.vscode/launch.json**. Use by going to menu: Debug > Start Debugging. Note that you shouldn't have to build the project first, as running these debuggers will just run `cargo run -mode c` for example.
* Further information is [here](https://gitter.im/Drops-of-Diamond/Development?at=5aca2b7227c509a774ed9908). Use CTRL+P before entering `ext install <insert-extension>`.

`/diamond_drops/.vscode/launch.json`:
```
{
  // Use IntelliSense to learn about possible attributes.
  // Hover to view descriptions of existing attributes.
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    // This is just for testing really;
    // it filters out all tests in the below cli target debug binary.
    {
      "type": "lldb-mi",
      "request": "launch",
      "name": "preLaunchTask",
      "target": "cli/target/debug/diamond_drops_cli-09a8a80ea507ccf8",
      "arguments": "preLaunchTask",
      "cwd": "${workspaceRoot}"
    },
    // These launch tests in each folder.
    {
      "type": "lldb-mi",
      "request": "launch",
      "name": "Launch node tests",
      "target": "node/target/debug/diamond_drops_node-7072f4dfac21a407",
      "cwd": "${workspaceRoot}"
    },
    {
      "type": "lldb-mi",
      "request": "launch",
      "name": "Launch env tests",
      "target": "env/target/debug/diamond_drops_env-b7af49c511cc1005",
      "cwd": "${workspaceRoot}"
    },
    // Not recommended -----------------------------------------------
    /* Other experiments which are old
    {
      "type": "lldb-mi",
      "request": "launch",
      "name": "Launch cli tests old",
      "target": "cli/target/debug/diamond_drops_cli-1511948c43191497",
      "cwd": "${workspaceRoot}"
    },
    */
    /* Other experiments which don't work
    {
      "type": "lldb-mi",
      "request": "launch",
      "name": "Launch Program",
      "target": "target/debug/cli",
      "cwd": "${workspaceRoot}",
    },
    {
      "type": "gdb",
      "request": "launch",
      "name": "Launch Program",
      "target": "/src/bin/bin.rs",
      "cwd": "${workspaceRoot}"
    },
    */
    /*
    {
      "type": "lldb-mi",
      "request": "launch",
      "name": "cargo make test-all",
      "arguments": "cargo make test-all",
      "target": "src/bin/bin.rs",
      "cwd": "${workspaceRoot}",
      "lldbmipath": "lldb-mi",
      "linux": {
        "terminal":"",
      },
    },
    {
      "type": "lldb-mi",
      "request": "launch",
      "name": "cargo make watch",
      "arguments": "cargo make watch",
      "target": "target/debug/cli",
      "cwd": "${workspaceRoot}",
      "lldbmipath": "lldb-mi",
      "linux": {
        "terminal":"",
      },
    },
    {
      "type": "lldb-mi",
      "request": "launch",
      "name": "Notary mode",
      "arguments": "-make n",
      "target": "cli/target/debug/diamond_drops_cli-09a8a80ea507ccf8",
      "cwd": "${workspaceRoot}",
      "lldbmipath": "lldb-mi",
    },
    {
      "type": "lldb-mi",
      "request": "launch",
      "name": "Proposer mode",
      "arguments": "-mode n",
      "target": "target/debug/diamond_drops_cli-09a8a80ea507ccf8",
      "cwd": "${workspaceRoot}",
      "lldbmipath": "lldb-mi",
    },
    {
      "type": "lldb-mi",
      "request": "launch",
      "arguments": "Both modes",
      "name": "cargo make b",
      "target": "target/debug/cli",
      "cwd": "${workspaceRoot}",
      "lldbmipath": "lldb-mi",
    },
    {
      "type": "lldb-mi",
      "request": "launch",
      "arguments": "cargo make docs",
      "name": "cargo make docs",
      "target": "target/debug/cli",
      "cwd": "${workspaceRoot}",
      "lldbmipath": "lldb-mi",
    }
    */
    /*
    {
      "type": "lldb-mi",
      "request": "launch",
      "name": "Launch Program",
      "target": "/src/bin/bin.rs",
      "cwd": "${workspaceRoot}"
    },
    */
    /*
    {
      "name": "Debug",
      "type": "gdb",
      "request": "launch",
      "target": "target/debug/diamond_drops",
      "cwd": "${workspaceRoot}"
    },
    */
    /*
    {
      "type": "lldb-mi",
      "request": "launch",
      "arguments": "mode -b",
      "name": "Debug - Mode - Both",
      "target": "target/debug/diamond_drops",
      "cwd": "${workspaceRoot}",
      "lldbmipath": "lldb-mi",
    },
    {
      "type": "lldb-mi",
      "request": "launch",
      "arguments": "mode -p",
      "name": "Debug - Mode - Proposer",
      "target": "target/debug/diamond_drops",
      "cwd": "${workspaceRoot}",
      "lldbmipath": "lldb-mi",
    },*/
    /*
    {
      "name": "Debug - Mode - Notary",
      "type": "lldb",
      "request": "launch",
      "program": "${workspaceFolder}/target/debug/diamond_drops",
      "args": "-mode n",
      "cwd": "${workspaceFolder}",
      "terminal": "integrated"
    },
    {
      "type": "lldb",
      "request": "launch",
      "name": "Debug - Mode - Proposer",
      "program": "${workspaceFolder}/target/debug/diamond_drops",
      "args": "-mode p",
      "cwd": "${workspaceFolder}",
      "terminal": "integrated"
    },
    {
      "type": "lldb",
      "request": "launch",
      "name": "Debug - Mode - Both",
      "program": "${workspaceFolder}/target/debug/diamond_drops",
      "args": "-mode b",
      "cwd": "${workspaceFolder}",
      "terminal": "integrated"
    }
    */
  ]
}
```

* Following is an example Build Task file **Diamond-drops/.vscode/tasks.json**. Use by going to menu: Tasks > Run Build Task. Note that Cargo tasks are already available via Tasks > Run Task.
```
{
  // See https://go.microsoft.com/fwlink/?LinkId=733558
  // for the documentation about the tasks.json format
  "version": "2.0.0",
  // Refer to https://stackoverflow.com/questions/31702041/multiple-commands-tasks-with-visual-studio-code/32290053#32290053
  "command": "bash",
  "type": "shell",
  "presentation": {
    "echo": true,
    "reveal": "always",
    "focus": false,
    "panel": "shared"
  },
  "args": [
      "-c"
  ],
  "tasks": [
    /* template
    {
      "label": "cargo ",
      "args": [
        "cargo","make", "all"
      ],
      "problemMatcher": [
        "$rustc"
      ]`
    },
    */
      {
        "label": "cargo make all",
        "args": [
          "cargo","make", "all"
        ],
        "group":  "build",
        "problemMatcher": [
          "$rustc"
        ]
      },
      {
        "label": "cargo make test-all",
        "args": [
          "cargo","make", "test-all"
        ],
        "group":  "test",
        "problemMatcher": [
          "$rustc"
        ]
      },
      {
        "label": "cargo make build; cargo make watch",
        // cargo install cargo-watch; is omitted for performance
        "args": [
          "cargo make build; cargo make watch"//"make", "p"
        ],
        "problemMatcher": [
          "$rustc"
        ]
      },
      {
        "label": "cargo make docs",
        "args": [
          "cargo make docs"
        ],
        "problemMatcher": [
          "$rustc"
        ]
      },
      // cargo make uml-X only works on a Mac,
      // https://github.com/Drops-of-Diamond/diamond_drops/issues/48
      {
        "label": "cargo make uml-chrome",
        "args": [
          "cargo make uml-chrome"
        ],
        "problemMatcher": [
          "$rustc"
        ]
      },
      {
        "label": "cargo make uml-firefox",
        "args": [
          "cargo make uml-firefox"
        ],
        "problemMatcher": [
          "$rustc"
        ]
      },
      {
        "label": "cargo make uml-brave",
        "args": [
          "cargo make uml-brave"
        ],
        "problemMatcher": [
          "$rustc"
        ]
      },
      {
        "label": "cargo make n",
        "command": "cargo",
        "args": [
          "make", "n"
        ],
        "problemMatcher": [
          "$rustc"
        ]
      },
      {
        "label": "cargo make b",
        "command": "cargo",
        "args": [
          "make", "b"
        ],
        "problemMatcher": [
          "$rustc"
        ]
      },
      {
        "label": "cargo build",
        "command": "cargo build",
        "group": {
          "kind": "build",
          "isDefault": true
        },
        "problemMatcher": [
          "$rustc"
        ]
      },
      {
        "label": "cargo run -- mode --help",
        "command": "cargo",
        "args": [
          "run", "--", "mode", "--help" 
        ],
        "problemMatcher": [
          "$rustc"
        ]
      },
      {
        "label": "cargo run -- mode -b",
        "command": "cargo",
        "args": [
          "run", "--", "mode", "-b" 
        ],
        "problemMatcher": [
          "$rustc"
        ]
      },
      {
        "label": "cargo run -- --help",
        "command": "cargo",
        "args": [
          "run", "--", "--help" 
        ],
        "problemMatcher": [
          "$rustc"
        ]
      },
    },
  ]
}
```