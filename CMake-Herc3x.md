> [Wiki](Home) ▸ [CMake Build Logic](CMake-Build-Logic) ▸ [CMake Scripts](CMake-Scripts) ▸ **Herc3x.cmake**

The Herc3x scripts, one per supported compiler, set the compiler flags as needed to implement the build options selected by the builder for each supported configuration.   

  - Herc31\_CoptsAppleGNU - gcc on (very old) macOS systems
  - Herc31\_CoptsGNU - gcc or clang on other than macOS
  - Herc31\_CoptsMSVC - Microsoft Visual Studio C (MVSC)
  - Herc31\_CoptsUnknown - unrecognized compiler (includes for the nonce clang on macOS)
  

- [Herc20\_TargetEnv.cmake](#herc20\_targetenv) - Probe target hardware and OS
- [Herc22\_Userland.cmake](#herc22\_userland) - Probe UNIX-like and macOS userland
- [Herc22\_UserlandWin.cmake](#herc22\_userlandwin) - Probe Windows userland
- [Herc22\_TargetEnv.cmake](#herc22\_targetenv) - Probe target hardware and OS
- [Herc25\_Compilergcclike.cmake](#herc25\_compilergcclike) - Probe gcc-like compilers
- [Herc25\_CompilerMSVC.cmake](#herc25\_compilermsvc) - Probe MSVC compilers
- [Herc28\_OptSelect](#herc28\_optselect) - Set build options


***

This Wiki page Copyright © 2018 by Stephen R. Orso.  This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License.  To view a copy of
this license, visit  http://creativecommons.org/licenses/by-sa/4.0/ or send
a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.