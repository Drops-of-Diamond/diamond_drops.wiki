* Download CLion [https://www.jetbrains.com/clion/buy/#edition=discounts](https://www.jetbrains.com/clion/buy/#edition=discounts)
  * Note: Discounts available such as Open Source, Student, Teacher, Startups, etc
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

* Features:
  * Code Analysis - errors shown whilst coding
  * Quick Documentation Popup
  * Navigation Actions 
    * Find Usage
    * Go to Class
    * Go to Super
  * File Structure view
  * Code Generation
  * Refactoring
  * Other Features - https://intellij-rust.github.io/features/

  * Shortcuts Help - Help > Keymap Reference
  * Find Action - CTRL + SHIFT + A
  * Find Anything - SHIFT TWICE 
  * Reformat Code - CTRL + ALT + L
  * Code Selection 
    * Select Block of Code 
      * Grow/Shrink Selection - ALT + UP/DOWN
  * Quick Documentation on Hover - FN + F1 (View > Quick Documentation)

* Troubleshooting
  * Problem 1: `error: Rust toolchain not found` shown with Run > Edit Configuration
    * Solution: Manually create file in hidden Jetbrains configuration folder .idea/misc.xml and add the following contents, then re-open the project:
```
<component name="RustProjectSettings">
    <option name="toolchainHomeDirectory" value="$USER_HOME$/.cargo/bin" />
    <option name="useCargoCheckAnnotator" value="true" />
</component>
```

* References
  * https://blog.jetbrains.com/clion/2018/03/from-cpp-to-native-development-rust-and-fortran-plugins-in-clion/#rust
  * https://intellij-rust.github.io/docs/quick-start.html
