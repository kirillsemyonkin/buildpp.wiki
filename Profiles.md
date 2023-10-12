Every profile is stored in `profile` level, and has an `is` value to determine its type. Its name is
unique and is optionally used in commands and during dependencies inheriting profiles. Default
profile is named `default`. Unlike dependencies, profiles are required to determine compiler.

Profiles may be copied and then extended with extra values using the `inherit` option:

```lsd
profile {
    default {
        is msvc
    }
    release {
        inherit default   # release also `is msvc`
    }
}
```

# Currently supported types

> ⚠️ Library type `static` is currently not properly supported.

## MSVC

Use `msvc`.

> ⚠️ If MSVC complains with `No such file or directory` on one of the standard library's headers,
    try running [`vcvars64`](https://learn.microsoft.com/en-us/cpp/build/building-on-the-command-line?view=msvc-170#developer_command_file_locations)
    in the current command prompt before using Build++. Not all shells support `vcvars64`.

```lsd
profile {
    default {
        is msvc

        compiler_path cl   # optional, default: `cl`
        standard c++20     # optional, supported:
                           # `c++14`, `c++17`, `c++20`, `c++latest`, `c11`, `c17`
        optimize speed     # optional, supported: `O1` (`size`), `O2` (`speed`)
        openmp true        # optional, enables OpenMP pragmas
        library shared     # optional, supported: `shared` (default), `static`
    }
}
```

## CUDA

Use `nvcc` or `cuda`.

```lsd
profile {
    default {
        is nvcc
        
        compiler_path nvcc   # optional, default: `nvcc`
        standard c++20       # optional, supported: `c++03`, `c++11`, `c++14`, `c++17`, `c++20`
        optimize O3          # optional, look up GNU or NVCC optimization levels
                             # or `src/profile/nvcc.rs` Build++ source code file
        dopt true            # optional, enables `dopt` flag
        library shared       # optional, supported: `shared` (default), `static`
    }
}
```

---

Types that will be added in future:

- [ ] GNU C++: `gnu` (`g++`).
- [ ] GNU C: `gcc`.
- Also add more optional values may be added in the future to current types.