> [Wiki](Home) ▸ [CMake Build Logic](CMake-Build-Logic) ▸ [CMake Scripts](CMake-Scripts) ▸ **Herc2x.cmake**

The Herc2x scripts probe the target system and compiler.  The last script uses the results of the probes and the user build options to set CMake variables that control the balance of the build and create config.h.  

- [Herc20\_TargetEnv.cmake](#herc20\_targetenv) - Probe target hardware and OS
- [Herc22\_Userland.cmake](#herc22\_userland) - Probe UNIX-like and macOS userland
- [Herc22\_UserlandWin.cmake](#herc22\_userlandwin) - Probe Windows userland
- [Herc25\_Compilergcclike.cmake](#herc25\_compilergcclike) - Probe gcc-like compilers
- [Herc25\_CompilerMSVC.cmake](#herc25\_compilermsvc) - Probe MSVC compilers
- [Herc28\_OptSelect](#herc28\_optselect) - Set build options

Only one of the two scripts Herc22\_Userland.cmake and Herc22\_UserlandWin.cmake are run when configuring Hercules depending on the target system.  Only one of the two scripts Herc25\_Compilergcclike.cmake and Herc25\_CompilerMSVC.cmake are run when configuring Hercules depending on the c compiler in use.  

#### [Herc20\_TargetEnv](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc20_TargetEnv.cmake)

This script probes the target system's characteristics.  This includes the size of the following types: `int`, ``size_t`, `long`, `int *`, and `off_t`.

If building for Windows or `off_t` is 8, large file system support is presumed to exist.  Otherwise, this script tests for GNU/Linux variables that indicate the availability of large file support, `_LFS_LARGEFILE` and `_LFS64_LARGEFILE`

#### [Herc22\_Userland](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc22_Userland.cmake)

GNU/Linux, BSD, and macOS systems only.

There are two Apple-specific tests in one section of this script.  Apart from that, there are no differences in the tests required for BSD, GNU/Linux, and macOS systems.  

There are a number of WIN32 tests left over from a prior design for the CMake build.  These should be removed from this script.  

#### [Herc22\_UserlandWin](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc22_UserlandWin.cmake)

Windows systems only.  Windows systems are relatively homogeneous; this script is not long.  Coments in the code are the best source of enlightenment about the script's logic.  

#### [Herc25\_Compilergcclike](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc25_Compilergcclike.cmake)

Used for gcc and c compilers that present a gcc appearance such as clang, including clang on macOS and on FreeBSD.

#### [Herc25\_CompilerMSVC](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc25_CompilerMSVC.cmake)

Used for the c compiler included with Microsoft Visual Studio 2008 and newer or Microsoft C++ Express Edition 2008.


#### [Herc28\_OptSelect](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc28_OptSelect.cmake)

This script combines builder-specified options and information from the target system, userland, and compiler to set variables that will a) control the remainder of the configuration and b) become the basis for `config.h`.  Despite this being a keystone of the CMake build scripts, most of it is straightforward.  

***

This Wiki page Copyright © 2018 by Stephen R. Orso.  This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License.  To view a copy of
this license, visit  http://creativecommons.org/licenses/by-sa/4.0/ or send
a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.