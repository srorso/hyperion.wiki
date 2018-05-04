> [Wiki](Home) ▸ [CMake Build Logic](CMake-Build-Logic) ▸ [CMake Scripts](CMake-Scripts) ▸ **CMake Prototype Files**

Two prototype files are used to create headers needed to compile Hercules.  Each defines C preprocessor macros.  A third prototype file creates the CMake script that is run as part of the uninstall target.  

- [CMakeconfig.h.in](#cmakeconfighin) - Used to create config.h
- [cmake_uninstall.cmake.in](#cmake_uninstallcmakein) - Used for the uninstall script
- [commitinfo.h.in](#commitinfohin) - Records git repository status in commitinfo.h


### [CMakeconfig.h.in](https://github.com/hercules-390/hyperion/blob/master/CMake/CMakeconfig.h.in)

This prototype is used to create config.h.  A config.h file is used for Hercules builds on all target systems including Windows.  

Windows-specific coding is located at the end of CMakeconfig.h.in, and comments describe Windows-specific requirements.  Some of those requirements exist to preserve source compatibility with the legacy NMake-based Windows build process for Hercules.  That legacy process did not have a configuration tool to probe the target Windows system's capabilities.   

### [cmake_uninstall.cmake.in](https://github.com/hercules-390/hyperion/blob/master/CMake/cmake_uninstall.cmake.in)

CMake does not create an uninstall target.  This prototype creates a script that is used to uninstall Hercules based on the installation manifest CMake creates when Hercules is installed.  It is based on a suggestion provided in the CMake community Wiki at:

> https://gitlab.kitware.com/cmake/community/wikis/doc/cmake/recipe/AddUninstallTarget.  

The [`exec_program`](https://cmake.org/cmake/help/v3.4/command/exec_program.html) command in the original suggestion is deprecated and fails on CMake 3.10 on Windows.  It has bee replaced in cmake_uninstall.cmake.in with [`execute_process`](https://cmake.org/cmake/help/v3.4/command/execute_process.html).


### [commitinfo.h.in](https://github.com/hercules-390/hyperion/blob/master/CMake/commitinfo.h.in)

This prototype is used by [Herc01\_GitVer.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc01_GitVer.cmake), described [here](CMake-Herc0x/#herc01\_gitver), to create commitinfo.h, a header file containing git status of the Hercules repository being used as the source.  This header is used by [version.c](https://github.com/hercules-390/hyperion/blob/master/version.c).

***

This Wiki page Copyright © 2018 by Stephen R. Orso.  This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License.  To view a copy of
this license, visit  http://creativecommons.org/licenses/by-sa/4.0/ or send
a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.