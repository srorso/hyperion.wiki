> [Wiki](Home) ▸ [CMake Build Logic](CMake-Build-Logic) ▸ **CMake Overview**

- [Supported Target Systems](#supported-target-systems) - UNIX-like, Windows, macOS
	+ [Systems Known to be Unsupported](#systems-known-to-be-unsupported) - NetBSD, OpenBSD
- [Supported Build Tools](#supported-build-tools) - JOM, Make, Ninja, NMake, Visual Studio, Xcode
- [Build Configurations](#build-configurations) - Release versus Debug
- [External Packages](#external-packages) - BZip2, PCRE, SoftFloat-3a, Zlib
- [The External Package Directory](#the-external-package-directory)
- [REXX Packages](#rexx-packages) - Open Object Rexx, Regina Rexx 

### Supported Target Systems

The CMake build scripts for Hercules supports the compilation of Hercules on the following systems:

- Windows 64-bit or newer using Visual Studio 2008 or newer.  
- GNU/Linux systems, such as Debian, Fedora, and Leap using GNU Make
- Other UNIX-like systems, including FreeBSD and Solaris, using BSD Make
- macOS using Xcode or Xcode Command Line Tools.  

The Ninja build tool is supported in all environments.  On Windows, the Visual Studio 2017 Build Tools may be used, and the JOM build tool may be used in place of the NMake or MSBuild build tool.  

#### Systems Known to be Unsupported

**NetBSD**: A number of changes are needed to enable builds of Hercules on NetBSD.  These are under investigation. 

**OpenBSD**: OpenBSD does not support Thread-Level Storage (TLS).  SoftFloat-3a For Hercules requires TLS.   

### Supported Build Tools

The CMake scripts for Hercules will create build scripts and configuration files for any of the following build tools:

| Tool | Config | System | Notes |
|------|--------|--------|-------|
|BSD Make|Single|BSD, macOS| N/A|
|GNU Make|Single|BSD, Linux, macOS, Solaris| N/A|
|JOM   | Single |Windows | [https://wiki.qt.io/Jom](https://wiki.qt.io/Jom). A replacement for NMake that includes support for parallel builds.|
|Ninja | Single |BSD, Linux, macOS, Solaris, Windows|[https://ninja-build.org](https://ninja-build.org).  An alternative to Make with a focus on speed.  It is faster; give it a try|
|NMake | Single |Windows| Deprecated by Microsoft. A stand-alone build tool provided with older Microsoft Software Development Kits, older versions of Visual Studio, and with Visual C Express Edition 2008.  |
|Visual Studio| Multiple|Windows|Can use the command line build tool devenv or MSBuild, or build in the IDE.  Visual Studio 2017 Build Tools can be used.|
|Xcode| Multiple|macOS|Can use the command line build tool Xcode-build or build in the IDE.  Xcode Command Line Tools can be used.|

CMake should be able to create build scripts and configuration files for any build tool supported on the target system by CMake.  But the above build tools have been tested.  

### Build Configurations

The CMake scripts for Hercules support two build configurations:

**Release**: Optimization at the O2 level with debugging information and symbols.  This really matches the configuration that would be expected with **RelWithDebInfo**.

**Debug**: No optimization (O0) with debugging information and symbols. 

**Release** is set up as **RelWithDebInfo** because Hercules-390 is under development.  A future activity would be to add **RelWithDebInfo** as a configuration type and make it the default.  

When using a single-configuration build tool (GNU or BSD Make, JOM, Ninja, NMake), the build configuration is fixed when CMake is run.  To build a different configuration, CMake must be re-run.  

When using a multi-configuration build tool (Visual C Express Edition, Visual Studio, Xcode), The build configuration is selected when the build tool is invoked.  CMake need not be re-run to build a different build configuration. 

Note: on macOS, the build configuration passed to CMake or CTest is case sensitive; `release` is _not_ the same as `Release`.  On Windows, the build configuration name is not case sensitive.  

### External Packages

Hercules uses the following external packages.  SoftFloat-3a For Hercules is required.  All others are optional, and if omitted, certain Hercules capabilities will not be included.  Build options exist to use previously-built external packages, and a build option allows multiple Hercules builds to share external package builds.   Absent options, external packages are built in the Hercules build directory.  

**SoftFloat-3a**:  The build scripts will clone and build SoftFloat-3a For Hercules from the Hercules-390 github project, or it will use a previously built SoftFloat-3a For Hercules if -DS3FH_DIR points to it.  

**BZip**: If the system-installed version of the BZip2 development library is at least as new as the version in the Hercules-390 project, it is used.  If BZip2 is not installed or is older than the version in the Hercules-390 project, the Hercules-390 repository for BZip2 is cloned and built during the Hercules build.  Build options exist to force use of the system-installed BZip2.

**Zlib**: If the version of the Zlib development library is at least as new as the version in the Hercules-390 project, it is used.  If Zlib is not installed or is older than that in the Hercules-390 project, the Hercules-390 repository for Zlib is cloned and built during the Hercules build.  Build options exist to force use of the system-installed Zlib.

**PCRE** (Windows only; not required for UNIX-like or macOS target systems.)  PCRE provides regular expression support to the Hercules Automatic Operator, which allows regular expressions in message definitions.  The build scripts will clone and build PCRE  from the Hercules-390 github project, or it will use a previously built PCRE if -DPCRE_DIR points to it.  

### The External Package Directory



### REXX Packages

The CMake scripts use REXX to execute the test programs in the tests directory (`runtest.rexx`)and to reduce the Hercules log output to test results (`redtest.rexx`).  Hercules will also optionally allows REXX scripts to be run from the Hercules console.  Either of two REXX packages are supported: [Open Object Rexx](http://www.oorexx.org) and [Regina Rexx](https://regina-rexx.sourceforge.io).  Other REXX packages might work with the .rexx scripts, but Hercules-390 cannot integrated with other REXX packages.  

On UNIX-like systems and macOS, the CMake scripts expect the REXX package(s) to be installed in standard system locations such as `/usr/bin` or `/usr/local/bin` depending on the distribution being used.  

On Windows, the CMake scripts query the Windows Registry to find the installation directory for each REXX package.  If building a 32-bit Hercules on a 64-bit system, the scripts look for a 32-bit version of each REXX package.  

### The CMake Scripts

The CMake build scripts include the following:

- [CMakeLists.txt](CMake-CMakeLists.txt-Files) files in each of three directories
- CMake scripts in subdirectory CMake with file extension .cmake, organized as follows:
	- Common functions (Herc0x.cmake)
	- Build options definition and syntax edits ([Herc1x.cmake](CMake-herc1x))
	- Probes of the target system, userland, and c compiler ([Herc2x.cmake](CMake-Herc2x))
	- Set compiler-specific options (Herc3x.cmake)
	- Create CMake targets for external packages (Herc41_CreateTargets.cmake)
	- Create CMake targets for Hercules (herc6x.cmake)
- A set of c sample programs used to test compiler and system properties, also in subdirectory CMake.  
- Two configuration prototype files with file extension .in, in CMake.

Comments within the build scripts are detailed and authoritative for the operation of each script.  The links above provide overview information about each script group and its members.  



***

This Wiki page Copyright © 2018 by Stephen R. Orso.  This work is licensed under the Creative
Commons Attribution-ShareAlike 4.0 International License.  To view a copy of
this license, visit  http://creativecommons.org/licenses/by-sa/4.0/ or send
a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.
