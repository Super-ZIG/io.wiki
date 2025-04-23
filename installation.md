<!----------------------------------- BEG ----------------------------------->

# Installation

> Setting up SuperZIG's io library in your project is straightforward.

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/maysara-elshewehy/SuperZIG-assets/refs/heads/main/dist/img/md/line.png" alt="line" style="display: block; margin-top:20px;margin-bottom:20px;width:500px;"/>
</div>

<!--------------------------------------------------------------------------->


<!----------------------------------- --- ----------------------------------->

- ### Prerequisites

    - Zig compiler (latest stable version recommended)
    - Git (for cloning the repository)

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/maysara-elshewehy/SuperZIG-assets/refs/heads/main/dist/img/md/line.png" alt="line" style="display: block; margin-top:20px;margin-bottom:20px;width:500px;"/>
</div>

<!--------------------------------------------------------------------------->


<!----------------------------------- --- ----------------------------------->

- ### Installation Steps

    - #### Add the dependency to your `build.zig.zon`

        ```bash
        zig fetch --save=io https://github.com/Super-ZIG/io/archive/refs/tags/<version>.tar.gz
        ```

        > After running the command below the lib will be added to your `build.zig.zon` file.


    - #### Modify your `build.zig` file

        > Add the following after declaring the executable.

        ```zig
        const io = b.dependency("io",
        .{
            .target     = target,
            .optimize   = optimize,
        });

        exe.root_module.addImport("io", io.module("io"));
        ```

    - #### Import the library in your code

        ```zig
        const io = @import("io");
        ```

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/maysara-elshewehy/SuperZIG-assets/refs/heads/main/dist/img/md/line.png" alt="line" style="display: block; margin-top:20px;margin-bottom:20px;width:500px;"/>
</div>

<!--------------------------------------------------------------------------->


<!----------------------------------- --- ----------------------------------->

- ### Troubleshooting

    > If you encounter any issues during installation, please check:

    - Your Zig compiler version is compatible

    - You have the correct import paths configured

    - Your build.zig file is properly set up

    > For additional help, please [open an issue](https://github.com/Super-ZIG/io/issues) on GitHub.

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/maysara-elshewehy/SuperZIG-assets/refs/heads/main/dist/img/md/line.png" alt="line" style="display: block; margin-top:20px;margin-bottom:20px;width:500px;"/>
</div>

<!--------------------------------------------------------------------------->


<!----------------------------------- END ----------------------------------->

<br>
<div align="center">
    <a href="https://github.com/maysara-elshewehy">
        <img src="https://img.shields.io/badge/Made with ❤️ by-Maysara-orange"/>
    </a>
</div>

<!--------------------------------------------------------------------------->
