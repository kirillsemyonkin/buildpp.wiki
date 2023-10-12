[Installing Rust](https://www.rust-lang.org/tools/install) is required to install Build++.

Then, you may install (and update) directly from this repository using [the following command](https://doc.rust-lang.org/cargo/commands/cargo-install.html):

```sh
cargo install --git https://github.com/kirillsemyonkin/buildpp
```

If installed successfully, with a proper Rust setup, it should automatically appear in your `PATH` environment variable, you can check if it works using the following command:

```sh
buildpp --version
```

> ⚠️ If `buildpp` command is not found, try selecting installation path using [Cargo's `--root ...` flag](https://doc.rust-lang.org/cargo/commands/cargo-install.html#option-cargo-install---root) and adding that to the `PATH` environment variable manually: [Windows](https://learn.microsoft.com/en-us/previous-versions/office/developer/sharepoint-2010/ee537574(v=office.14)#to-add-a-path-to-the-path-environment-variable) *(insert here a better MSDN URL if you found one)*, [Arch](https://wiki.archlinux.org/title/environment_variables#Defining_variables) (as a Linux example).

> ⚠️ Cargo installation may collide with your OS's package manager or other `PATH`-set binaries (although that can barely be googled for some reason?). Usual application installation hygiene guidelines apply.