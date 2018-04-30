> [Wiki](Home) ▸ [CMake Scripts](CMake-Build-Scripts-For-Hercules) ▸ **CMake HOWTO**

- [Add a source file](#add-a-source-file)
- [Add an executable or library](#add-an-executable-or-library)
- [Add a header test](#add-a-header-test)
- [Add a runtest case](#add-a-runtest-case)

### Add a Source File

Edit [Herc61\_SlibSource.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc61_SlibSource.cmake).  Add the new file name to the `<target>_sources` CMake variable, where \<target> is the name of the executable, shared library, or loadable module that should include the new file.  

Header files should be added to the same target as the c progarm that uses them.  Global header files should be added to `headers_sources`.  

At the end of Herc61\_SlibSource.cmake, the source file variables are altered as required for a Windows build.  If the file being added is for Windows only, it should be added here.  If the file being added is not used for Windows, it should be removed here.   

Herc61\_SlibSource.cmake includes comments and current coding that illustrates all of the above.  


### Add an Executable Or Library

CMake refers to executables, shared libraries, and loadable modules as targets, and adding any of these means creating a new target.  Functions exist in [Herc00\_Includes.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc00_Includes.cmake) to standardize target creation within the Hercules build.  

First, edit [Herc61\_SlibSource.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc61_SlibSource.cmake) as described above to add the source files and headers required to compile the target.  It does not matter if the new target is an executable, shared library, or loadable module.  

Second, edit [Herc60\_CreateTargets.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc60_CreateTargets.cmake) to add the new target.  Add the new executable, shared library, or loadable module near where other targets of the same type are added.  Use the existing `herc_Define_Shared_Lib` or `Herc_Define_Executable` statements as examples.  

Third, if adding a loadable module, add a `target_link_libraries()` statement for the added module on the shared library `herc` to allow for a successful build on Windows or macOS; look for `hdt1025c` for an example.  


### Add a Header Test

Before you begin, review the CMake scripts that contain test for headers and the like to determine which script should be modified, and review the functions available to test for headers etc.   

Start by adding the appropriate test(s) to the appropriate script.  

Then, and only if source code needs to be aware of the test result, modify [cmakeconfig.h.in](https://github.com/hercules-390/hyperion/blob/master/CMake/CMakeconfig.h.in) to include a #cmakedefine statement to expose the test result to the c compiler.  

#### Scripts Containing Header Tests

Tests for headers, functions, or structures exist in several places, depending on the nature of the test.  Use the following as a guide to the file to be used for a particular test:

| File | Appropriate Tests   |
| ---- | ----- |
|[**Herc20_TargetEnv.cmake**](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc20_TargetEnv.cmake) |Hardware and operating system characteristics.|
|[**Herc22_Userland.cmake**](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc22_Userland.cmake)|Userland characteristics of UNIX-like systems.  This script is not run when Hercules is configured on a Windows system.|
[**Herc22_UserlandWin.cmake**](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc22_UserlandWin.cmake)|Userland characteristics of Windows systems.  This script is not run when Hercules is configured on a UNIX-like or macOS system.|
[**Herc25_Compilergcclike.cmake**](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc25_Compilergcclike.cmake)|Characteristics of the installed gcc compiler.  This script is also used for gcc-like compilers such as clang.|
[**Herc25_CompilerMSVC.cmake**](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc25_CompilerMSVC.cmake)|Characteristics of the compiler included with Microsoft Visual Studio.|

#### Header etc. Testing Functions.  

Functions exist in [Herc00\_Includes.cmake](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc00_Includes.cmake) to standardize testing for headers, functions, and structures within the Hercules build.  These functions also standardize the variables that hold the result of the test.  

- herc\_Check\_Include\_Files  - Test for a header and set the HAVE_ variable
- herc\_Check\_Function       - Test for a function and set the HAVE_ variable
- herc\_Check\_Struct\_Member  - Test a structure for a member and set HAVE_STRUCT
- herc\_Check\_Symbol\_Exists  - Test whether a string exists as a macro or identifier


### Add a Runtest Case

File [tests/CMakeLists.txt](https://github.com/hercules-390/hyperion/blob/master/tests/CMakeLists.txt) creates the test cases run by CTEST, or by referencing the `test` or `check` targets in the build tool (_e.g._, make, Ninja).  Tests are grouped by category.  

First, add the new test script to the `tests` directory.  

Second, add the test file name to the appropriate group in `tests/CMakeLists.txt`.  

***

This Wiki page Copyright © 2018 by Stephen R. Orso.  This work is licensed under the Creative
Commons Attribution-ShareAlike 4.0 International License.  To view a copy of
this license, visit  http://creativecommons.org/licenses/by-sa/4.0/ or send
a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.