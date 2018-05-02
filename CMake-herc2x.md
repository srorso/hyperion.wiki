> [Wiki](Home) ▸ [CMake Build Logic](CMake-Build-Logic) ▸ [CMake Scripts](CMake-Scripts) ▸ **Herc2x.cmake**

The Herc2x scripts probe the target system and compiler.  The last script uses the results of the probes and the user build options to set CMake variables that control the balance of the build and create config.h.  

- [Herc20\_TargetEnv.cmake](#herc20\_targetenv) - Probe target hardware and OS
- [Herc22\_Userland.cmake](#herc22\_userland) - Probe UNIX-like and macOS userland
- [Herc22\_UserlandWin.cmake](#herc22\_userlandwin) - Probe Windows userland
- [Herc22\_TargetEnv.cmake](#herc22\_targetenv) - Probe target hardware and OS
- [Herc25\_Compilergcclike.cmake](#herc25\_compilergcclike) - Probe gcc-like compilers
- [Herc25\_CompilerMSVC.cmake](#herc25\_compilermsvc) - Probe MSVC compilers
- [Herc28\_OptSelect](#herc28\_optselect) - Set build options

#### [Herc20\_TargetEnv](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc20_TargetEnv.cmake)



#### [Herc22\_Userland](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc22_Userland.cmake)

#### [Herc22\_UserlandWin](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc22_UserlandWin.cmake)

#### [Herc22\_TargetEnv](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc22_TargetEnv.cmake)

#### [Herc25\_Compilergcclike](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc25_Compilergcclike.cmake)

#### [Herc25\_CompilerMSVC](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc25_CompilerMSVC.cmake)

#### [Herc28\_OptSelect](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc28_OptSelect.cmake)


- Herc22\_TargetEnv to probe the target system hardware and OS.
- One of the next two scripts are run to probe the headers, structures, and functions available to build Hercules.
- Herc22\_Userland (UNIX-like and macOS)
- Herc22\_UserlandWin (Windows)
- One of the next two scripts is run to determine the capabilities of the c compiler.  The same tests are used for clang and gcc.  
- Herc25\_Compilergcclike (UNIX and macOS).  
- Herc25\_CompilerMSVC (Windows)
- Herc28\_OptSelect combines builder-specified options and information from the target system, compiler, and userland to set variables that will a) control the remainder of the configuration and b) become the basis for `config.h`.



***

This Wiki page Copyright © 2018 by Stephen R. Orso.  This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License.  To view a copy of
this license, visit  http://creativecommons.org/licenses/by-sa/4.0/ or send
a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.