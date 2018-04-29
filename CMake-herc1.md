<style>
    th.noborder, td.noborder {
        border-style: none;
    }
    li.spaced:not(:last-child) {
        margin-bottom: 5px;
    }

</style>
> [Wiki](Home) ▸ [CMake Scripts](CMake-Build-Scripts-For-Hercules) ▸ **Herc1*.cmake**


Two scripts define the Hercules build options, set defaults for those options, and edit user-provided option values.

### [Herc10\_OptDef](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc10_OptDef.cmake) 
- Defines Hercules-specific build options
- Defines a short description and longer help text for those options.
- Creates a list of all defined options to enable display of help text by the parent CMakeLists.txt.  
- Sets defaults for all options.  Defaults may vary depending on system type (Windows, macOS, UNIX-like).  

### [Herc12\_OptEdit](https://github.com/hercules-390/hyperion/blob/master/CMake/Herc12_OptEdit.cmake)
<ul style="margin-bottom: 0px">
<li>- If help has been requested (`-DHELP=YES`), displays help and returns without editing any options.
<li>- Edits all yes-no options for a valid abbreviation of Yes or No.
<li>- If c options have been provided in `ADD-CFLAGS` and/or `OPTIMIZATION`, run a trial compilation to validate the options.  
<li>- Validates the Bzip2-related options for consistency.  For example, one cannot specify `-DCCKD-BZIP2=Yes` and `-DBZIP2=NO`.
<li>- Validates the Zlib-related options for consistency.  
<li>- Verifies that all directory options, _e.g.,_ `-DBZIP2_DIR`, point to existing directories that contain an importable CMake target for the respective package.  
<li>- Verifies that the `-DEXTPKG_DIR` directory either exists or can be created.  
<li>- For Windows builds that include Open Object Rexx and/or Regina Rexx, ensures that an installed version of the external package matches the bit-ness of Hercules being built.  One cannot use a 32-bit version of either REXX application with a 64-bit Hercules and vice versa.  
</ul>