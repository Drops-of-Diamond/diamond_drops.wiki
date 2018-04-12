* Setup Rust Plugin in CLion IDE
  * CLion > CTRL+SHIFT+A > Settings > Plugins > Install JetBrains plugin.. > Rust > Restart

* Use Rustup to switch between the Rust Stable and Rust Nightly
  * Reference: https://github.com/rust-lang-nursery/rustup.rs
    ```bash
    rustc --version
    rustup default nightly
    rustup default stable
    ```

* Open Existing project
* Setup Debugging
  * Run > Edit Configurations
  * Click '+' > Cargo Command > 
    * Name: "debugging - <INSERT_PROJECT_NAME>"
    * Command: "run" (i.e. `cargo run)
    * Channel: "nightly" (or `stable`)
    * Working Directory: "/Users/<INSERT_USERNAME>/<INSERT_RUST_ROOT> (i.e. choose root directory with .toml file)
  * Click OK
  * Choose from "debugging - <INSERT_PROJECT_NAME>" from drop-down in Navigation Bar
  * Add Breakpoints in your code
  * Choose Run > Debug 'debugging - <INSERT_PROJECT_NAME>'
  * Step through code in Debugging panel 

* References
  * https://blog.jetbrains.com/clion/2018/03/from-cpp-to-native-development-rust-and-fortran-plugins-in-clion/#rust
  * https://intellij-rust.github.io/docs/quick-start.html
