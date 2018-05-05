> [Wiki](Home) ▸ [CMake Build Logic](CMake-Build-Logic) ▸ [CMake Scripts](CMake-Scripts) ▸ **Herc6x.cmake**


- Herc60\_CreateTargets is run to create all Hercules targets.  Mapping of source file names to targets is in Herc61\_SlibSources.  

- [Herc60\_CreateTargets.cmake](#herc60_createtargets) - Create targets to build Hercules executables, libraries, and loadable modules.  
- [Herc61\_SlibSource.cmake](#herc61_slibsource) - Create source file and header lists for Hercules targets.  
- [Herc65\_ExtPackageWinCopy.cmake](#herc65_extpackagewincopy) - Copy package libraries to binary directory.

### [Herc60\_CreateTargets.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc60_CreateTargets.cmake)

Create source file and header lists for Hercules targets.  These lists are used by Herc60\_CreateTargets.cmake to create targets.  

### [Herc61\_SlibSource.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc61_SlibSource.cmake)

### [Herc65\_ExtPackageWinCopy.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc65_ExtPackageWinCopy.cmake)

This script copies shared libraries generated from external packages to the Hercules build directory when the target system is Windows.  

***

This Wiki page Copyright © 2018 by Stephen R. Orso.  This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License.  To view a copy of
this license, visit  http://creativecommons.org/licenses/by-sa/4.0/ or send
a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.