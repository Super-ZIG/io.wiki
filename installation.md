> Before you begin, ensure you have the following installed:
- [Zig Language](https://ziglang.org/download/) (version 0.0.13 or later)

---

- ## Add the dependency to your `build.zig.zon`
    
    ```bash
    zig fetch --save=io https://github.com/Super-ZIG/io/archive/refs/tags/_version.tar.gz
    ```    
    
    > **Replace** `_version` _with_ **last version**.
    
    > After running the command below the lib will be added to your `build.zig.zon` file. 


- ## Modify your `build.zig` file

    > Add the following after declaring the executable. 

    ```zig
    const io = b.dependency("io",
    .{
        .target     = target,
        .optimize   = optimize,
    });

    exe.root_module.addImport("io", io.module("io"));
    ```

- ## Import the library in your code

    ```zig
    const io = @import("io");
    ```