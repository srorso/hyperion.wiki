> [Wiki](Home) ▸ [CMake Build Logic](CMake-Build-Logic) ▸ [CMake Scripts](CMake-Scripts) ▸ **CMake C programs**

A set of c programs are used to test compiler characteristics.

- [CMakeHercTestAtomic.c](#cmakeherctestatomicc)
- [CMakeHercTestC11Atomic.c](#cmakeherctestc11atomicc)
- [CMakeHercTestC99FlexArrays.c](#cmakeherctestc99flexarraysc)
- [CMakeHercTestPackedStruct.c](#cmakeherctestpackedstructc)
- [CMakeHercTestRegparm3.c](#cmakeherctestregparm3c)
- [CMakeHercTestStrictAliasing.c](#cmakehercteststrictaliasingc)
- [CMakeHercTestStructPadding.c](#cmakehercteststructpaddingc)
- [CMakeHercTestSync.c](#cmakeherctestsyncc)

Most of these programs are run via CMake `try_compile` commands coded in functions defined in [Herc00\_Includes](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc00_Includes.cmake).  

### [CMakeHercTestAtomic.c](https://github.com/hercules-390/hyperion/blob/master/CMake/CMakeHercTestAtomic.c)

Compiled by a `try_compile` command, this program tests if selected atomic operations are supported by the c compiler.  This program is run only if C11 atomic operations are not available.  

Scripts [Herc25\_Compilergcclike.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc25_Compilergcclike.cmake) and [Herc25\_CompilerMSVC.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc25_CompilerMSVC.cmake) for gcc-like and MSVC compilers respectively used this c program directly.

### [CMakeHercTestC11Atomic.c](https://github.com/hercules-390/hyperion/blob/master/CMake/CMakeHercTestC11Atomic.c)

Executed by a `try_run` command in function `herc_Check_C11_Atomics` in Herc00\_Includes.cmake; while this confounds cross-compilation, gcc 4.9.2 requires program execution because the test result comes from a function call, not a macro definition.  

This c program creates a CMake script of set commands that create CMake variables defining whether C11 Atomics are lock-free.  The script name is determined by the caller of the `herc_Check_C11_Atomics` function.  The file is currently named `CMakeHercC11LockFree.cmake` and is built in the binary directory.  

Scripts [Herc25\_Compilergcclike.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc25_Compilergcclike.cmake) and [Herc25\_CompilerMSVC.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc25_CompilerMSVC.cmake) for gcc-like and MSVC compilers respectively used this c program by calling `herc_Check_C11_Atomics`.  

### [CMakeHercTestC99FlexArrays.c](https://github.com/hercules-390/hyperion/blob/master/CMake/CMakeHercTestC99FlexArrays.c)

### [CMakeHercTestPackedStruct.c](https://github.com/hercules-390/hyperion/blob/master/CMake/CMakeHercTestPackedStruct.c)

### [CMakeHercTestRegparm3.c](https://github.com/hercules-390/hyperion/blob/master/CMake/CMakeHercTestRegparm3.c)

### [CMakeHercTestStrictAliasing.c](https://github.com/hercules-390/hyperion/blob/master/CMake/CMakeHercTestStrictAliasing.c)

### [CMakeHercTestStructPadding.c](https://github.com/hercules-390/hyperion/blob/master/CMake/CMakeHercTestStructPadding.c)

### [CMakeHercTestSync.c](https://github.com/hercules-390/hyperion/blob/master/CMake/CMakeHercTestSync.c)

Compiled by a `try_compile` command, this program tests if selected \_sync_ built-in functions are available in the c compiler.  This program is run only if C11 atomic operations _and_ Atomic operations are not available.  

Scripts [Herc25\_Compilergcclike.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc25_Compilergcclike.cmake) and [Herc25\_CompilerMSVC.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc25_CompilerMSVC.cmake) for gcc-like and MSVC compilers respectively used this c program directly.

***

This Wiki page Copyright © 2018 by Stephen R. Orso.  This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License.  To view a copy of
this license, visit  http://creativecommons.org/licenses/by-sa/4.0/ or send
a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.