# Welcome to the lsw-build2 wiki!

## Purpose

1. To build stable static binaries of L-SMASH and L-SMASH Works plugins __as easy as possible__.
2. To ease building static binaries.
3. The moderately computer-literated can handle.

## Why MSYS2 and TDM-GCC?

The old MSYS has no `nproc` command and therefore does not allow parallel `make`, i.e. `make -j12`. MSYS2 has this and therefore requires much less build time. MSYS2, however, introduce breaking updates from time to time.

The default mingw-w64 compiler that comes with pacman is not "static-library friendly" and does not use sjlj-exception model. Though the static thing may be solved (as in the [Media Auto Build Suite](https://github.com/jb-alvarado/media-autobuild_suite)), the sjlj thing causes instability, such as mysterious crashing. Since building a toolchain is very time consuming, I opt for the TDM-GCC-w64 toolchain.


## Default operations in brief
1. Download and setup MSYS2
2. modify `/etc/profile` to ensure clean and working Environment Variables
3. Get TDM-GCC (gdb debugger excluded) and various tools via pacman(such as make, 7zip, git)
4. Get patches from MSYS2 repo
5. Builds zlib
6. Builds bzip2
7. Builds openjpeg1.5
8. Builds libopus
9. Builds L-SMASH
10. Builds FFmpeg
11. Builds L-SMASH Works vapoursynth plugin and AviUtl plugin
12. If Visual Studio 2012 or 2013 is installed, builds AviSynth plugin
13. Poll and package binaries in to a single folder with date in filename
14. (Optional) builds opencv and other stuff


## First-time building

see [README.md](https://github.com/MaverickTse/lsw-build2/blob/master/README.md) or [日本語説明](https://github.com/MaverickTse/lsw-build2/blob/master/readme_jp.md)


## Building OpenCV

After you have built LSW without error, you should be able to build OpenCV by running:
* `./bld_ocv32.sh` (openCV +contrib, -text, -cuda, RELEASE x86 build; Use with `mingw32_shell.bat`)
* `./bld_ocv32d.sh` (openCV +contrib, -text, -cuda, DEBUG x86 build)
* `./bld_ocv64.sh` (openCV +contrib, -text, -cuda, RELEASE x64 build; Use with `mingw64_shell.bat`)
* `./bld_ocv64d.sh` (openCV +contrib, -text, -cuda, DEBUG x64 build)

## What may goes wrong?
The *nix build tools are fragile and things break easily. You may bump into the following occasionally:
* Cannot download something
* MSYS2 launch failure
* Compiler/Build Errors
* Some expected binaries missing
* Binaries runtime-error

## What if something goes wrong?

* Wait for 3 days and try again with CLEAN MSYS2 installation (i.e. run the VBscript again). If problem persist, open an [ISSUE](https://github.com/MaverickTse/lsw-build2/issues) here. If you can also find out the FIRST ERROR and report back, that will be a great help.

* Clean up your (System) PATH variable

* try in a Virtual machine

DO REPORT if you find a problem lasting for more than 3 days.

## Feature requests

Since I'm not paid for this, there is no guarantee I will answer any request. Patches welcome however.

## Collaboration

Extremely welcome!