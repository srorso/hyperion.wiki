> [Wiki](Home) ▸ **CMake Scripts**

- [Supported Target Systems](#supported-target-systems)
- [External Packages](#external-packages)
- [The CMake Scripts](the-cmake-scripts)
- 

### Supported Target Systems

The CMake build scripts for Hercules supports the compilation of Hercules on the following systems:

- Windows 64-bit or newer using Visual Studio 2008 or newer.  
- GNU/Linux systems, such as Debian, Fedora, and Leap using GNU Make
- UNIX-like systems, including FreeBSD and Solaris, using BSD Make
- macOS using Xcode or Xcode Command Line Tools.  

The Ninja build tool is supported in all environments.  On Windows, the Visual Studio 2017 Build Tools may be used, and the JOM build tool may be used in place of the NMake or MSBuild build tool.  

### External Packages

### The CMake Scripts

The CMake build scripts include the following:

- [CMakeLists.txt](CMake-CMakeLists.txt-Files) files in each of three directories
- CMake scripts in subdirectory CMake with file extension .cmake, organized as follows:
	- Common functions (Herc0*.cmake)
	- Build options definition and syntax edits ([Herc1x.cmake](CMake-herc1x))
	- Probes of the target system, userland, and c compiler [Herc2x.cmake](CMake-Herc2x)
	- Set compiler-specific options (Herc3*.cmake)
	- Create CMake targets for external packages (Herc41_CreateTargets.cmake)
	- Create targets for Hercules (herc6*.cmake)
- A set of c sample programs used to test compiler and system properties, also in subdirectory CMake.  
- Two configuration prototype files with file extension .in, in CMake.

Comments within the build scripts are detailed and authoritative for the operation of each script.  The links above provide overview information about each script group and its members.  



***

This Wiki page Copyright © 2018 by Stephen R. Orso.  This work is licensed under the Creative
Commons Attribution-ShareAlike 4.0 International License.  To view a copy of
this license, visit  http://creativecommons.org/licenses/by-sa/4.0/ or send
a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.
