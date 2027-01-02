---
title: Packaging
---

There's some considerations to make when packaging felix86 for your distro.

## Build requirements
- CMake, GCC or Clang, `nasm`, `xxd`, `autoconf`, `pkg-config`
- OpenGL/Vulkan/X11/Wayland dev packages for thunks
- x86-64 binutils or `lld`/`llvm-strip`/`llvm-readelf`

## Build options
These are the build options we recommend.

| Option | Default | Recommended for packages | Description |
|---|---|---|---|
| `CMAKE_BUILD_TYPE` | `RelWithDebInfo` | `Release` | `Release` also enables LTO |
| `CMAKE_INSTALL_PREFIX` | `/usr/local` | `/usr` | Must be set when configuring, points the binfmt.d files to felix86 |
| `FELIX86_MONTHLY_RELEASE` | `OFF` | `ON` | Shows the version as a release instead of a git hash |
| `FELIX86_PACKAGE_MANAGED` | `OFF` | `ON` | Installs the binfmt.d files and disables `felix86 -b`, `-B` and `-u` |
| `FELIX86_BUILD_THUNKING` | `ON` | `ON` | Builds thunking support. The x86-64 thunk libraries are built separately |
| `FELIX86_CONFIG_PATH` | `/etc/opt/felix86/config.toml` | `/etc/felix86/config.toml` | System-wide configuration file |
| `FELIX86_DEFAULT_ROOTFS_PATH` | `/opt/felix86/rootfs` | `/var/lib/felix86/rootfs` | Rootfs path used when `general.rootfs_path` is not set in the config file |
| `FELIX86_DEFAULT_THUNKS_PATH` | `/opt/felix86/lib` | `/usr/lib/felix86` | Thunk library path used when `general.thunks_path` is not set in the config file |
| `FELIX86_SYSTEM_PROFILES_PATH` | `/opt/felix86/profiles` | `/usr/share/felix86/profiles` | System-wide profiles directory |
| `FELIX86_X86_CROSS` | `x86_64-linux-gnu-` on RISC-V | default | Prefix of the x86-64 binutils, falls back to LLVM's tools if they aren't found |

## What should you package?

You should package the `felix86` binary, and the thunk libraries. The `felix86` binary is built for RISC-V, the thunk libraries are built for **x86-64**. You could use a cross-compiler or you can use an x86 machine for the thunks. The thunk libraries may be best as a separate package that `felix86` pulls.

Whether you package a rootfs is your choice. Usually we tell people to install it from our installer script. People can also provide their own rootfs. On distros like Nix, you might instead prefer to build it yourself. Consult [felix86-emu/rootfs](https://github.com/felix86-emu/rootfs/) to see how it's created and [felix86-emu/install/rootfs.sh](https://github.com/felix86-emu/install/blob/main/rootfs.sh) to see how it's installed.

We recommend making a `felix86` package that just installs the emulator and thunks. On first run, felix86 will recommend the user to install a rootfs using the script. The install script will install it at `felix86 --get-config general.rootfs_path`, which should be the `FELIX86_DEFAULT_ROOTFS_PATH` cmake option if no path is set.

## Conflicts

The package will conflict with any other x86 userspace emulators that are binfmt registered, such as `qemu-user-binfmt`.

## Runtime dependencies
These host-side libraries may be loaded at runtime.

Needed for Vulkan and OpenGL thunks, should be installed by default:
`libvulkan.so.1`, `libGL.so.1`, `libGLX.so.0`, `libX11.so.6`, `libxcb.so.1`

Optional: `libwayland-client.so.0`, `libEGL.so.1`, `libluajit-5.1.so.2`