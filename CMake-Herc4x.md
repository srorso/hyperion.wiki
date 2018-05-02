> [Wiki](Home) [CMake Build Logic](CMake-Build-Logic) ▸ [CMake Scripts](CMake-Scripts) ▸ **Herc6x.cmake**

The Herc41_ExtPackageBuild script calles Herc03\_ExtPackageBuild for each external package that must be built from source when Hercules is built.  

Herc03\_ExtPackageBuild.cmake is not called for a given external package when any of the following are true for that package:

- The package has been excluded from Hercules by using `-D\<pkg>=NO`
- The use of a system-installed package has been forced `-D\<pkg>=SYSTEM`
- A pre-build package is to be used `-D\<pkg>_DIR=\<pkg\_path>`
- The package is not required, _e.g.,_ PCRE when the target system is not Windows.  


***

This Wiki page Copyright © 2018 by Stephen R. Orso.  This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License.  To view a copy of
this license, visit  http://creativecommons.org/licenses/by-sa/4.0/ or send
a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.