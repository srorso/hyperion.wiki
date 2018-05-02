> [Wiki](Home) ▸ [CMake Build Logic](CMake-Build-Logic) ▸ [CMake Scripts](CMake-Scripts) ▸ **Herc0x.cmake**

Four utility scripts provide standardized functionality for the remaining CMake build scripts.  

- [Herc00\_Includes.cmake](#herc00\_includes) - standardized functions
- [Herc01\_GitVer.cmake](#herc01\_gitver) - create commitinfo.h from git status
- [Herc02\_ExtPackageBuild.cmake](#Herc02\_extpackagebuild.cmake) - Build an external package
- [Herc03\_CopySharedLib.cmake](#herc03\_copysharedlib) - (Windows) copy shared library

#### [Herc00\_Includes](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc00_Includes.cmake) 


----
#### [Herc01\_GitVer](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc01_GitVer.cmake)

This CMake script checks if the Hercules source directory is a repository clone.  If it is, it uses git commands to extract the status of the repository.  The script then runs `configure_file` to create a commitinfo.h header using the extracted status.  

If the source directory is not a cloned repository or if the git commands fail, dummy values are used to populate commitinfo.h

This CMake script is the target of an Add\_Custom\_Command call in [Herc60\_CreateTargets.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc60_CreateTargets.cmake]) and is executed directly by the root [CMakeLists.txt](https://github.com/hercules-390/hyperion/blob/master/CMakeLists.txt) script.  

----
#### [Herc02\_ExtPackageBuild](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc02_ExtPackageBuild.cmake)

This script contains the herc_ExtPackageBuild function.  The function is defined in a separate script only because it is a long function.  Logically it would make sense to include it in Herc00\_Includes.cmake if it were shorter.  

This function clones an external package, runs a CMake configure on it, and imports the target created by the CMake configure.  It also does the externalproject_add command to cause the cloned external package to be configured and built when Hercules is configured and built.  

----
#### [Herc03\_CopySharedLib](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc03_CopySharedLib.cmake)

This CMake script is the target of Add\_Custom\_Command calls in Herc65\_ExtPackageWinCopy.cmake.  The added commands ensure that shared libraries created by executable packages are copied to the Hercules binary directory when Hercules is built on Windows.

This script and the commands are not needed on UNIX-like and macOS builds because the shared libraries are located using the RPATH setting in the calling executable or shared library.

***

This Wiki page Copyright © 2018 by Stephen R. Orso.  This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License.  To view a copy of
this license, visit  http://creativecommons.org/licenses/by-sa/4.0/ or send a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.