# Installation Guide for SuperZIG I/O Library

## Prerequisites
Before you begin, ensure you have the following installed:
- [Zig Language](https://ziglang.org/download/) (version 0.0.13 or later)

---

1. Add the dependency to `build.zig.zon`:

    > **Replace** `_version` _with_ **last version**.

    > **Replace** `_hash` _with_ **hash provided by zig builder**.

    ```zig
    .dependencies = 
    .{
        .io = 
        .{
            .url    = "https://github.com/Super-ZIG/io/archive/refs/tags/_version.tar.gz",
            .hash   = "_hash"
        },
    };
    ```

2. Modify your `build.zig` file:

    > Add the following after declaring the executable. 

    ```zig
    const io = b.dependency("io",
    .{
        .target     = target,
        .optimize   = optimize,
    });

    exe.root_module.addImport("io", io.module("io"));
    ```

3. Import the library in your code:

    ```zig
    const io = @import("io");
    ```