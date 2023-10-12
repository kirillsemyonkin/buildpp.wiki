# Creating a project

Using the `buildpp new --name <project-name> --is <binary|library>` command you can create a Build++ `Hello world!` project. You will be met with a following project structure, consisting of a source code folder and a configuration file:

```tree
├── src
│   └── main.cpp | lib.cpp
└── build++.lsd
```

> *Command for setting up a currently existing project as Build++ is yet to come.*

# Basic Configuration

The `build++.lsd` configuration file describes the project itself and instructions on what compilers and other projects to use. It consists of 4 sections (also see `example.build++.lsd` in the root of the repository):

- Metadata, like `name` and `version`, optionally `run` command.
- Dependencies, be it other Build++ projects, compiled libraries or something else.
- Profiles that select which compiler to use and what flags to pass to it.

```lsd
name project-name      # required
version 0.1.0          # required, `0.1.0` is done by `buildpp new`

run mpiexec -n 16 {}   # optional,
                       # use `{}` to substitute executable file path
                       # default value is `{}`

# also:
run [ mpiexec -n 16 {} ]
run {
    command mpiexec
    arguments [ -n 16 {} ]
}
```

# Your Source Code

Source directory has to contain either `main.cpp` file for `binary` projects and/or `lib.cpp` for `static` or `shared` `library` projects.

> ⚠️ Some compilers will use a different extension (like CUDA's `.cu`).

Building a project will require an `--is` build type just like in the `new` command above if you make your project be both `binary` and `library` by having both `main.cpp` and `lib.cpp` files. Otherwise, Build++ will be able to determine the build type just from the either one's file name alone.

> *Specifying custom entry source file may be added in future, but then explicit build type during `build` (`--is` or configuration variable) may be required.*

If you want help on structuring your Build++ code, navigate to the Effective C++ page.