See _paradigma_, in this case the existing body of code.  
Not all code adheres to these suggestions.
Malformed correct code is infinitely better than well formed incorrect code.
# Indentation
Blocks should be indented by four blanks.  
Avoid tab characters.

Braces are put on separate lines aligned with the keyword that starts the block, for example:

<pre>
    if(!pCTCBLK)
    {
        strlcpy(pBuffer,"*Uninitialized",iBufLen);
    }
</pre>
<!--
## Indent parameter list
The following command should format a program according to these suggestions:

`indent -bad -bl -blf -bli4 -bls -cbi4 -ci4`

-->
# Comments
Some favour C++ line comments though these are not strictly C. 