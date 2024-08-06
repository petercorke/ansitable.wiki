Welcome to the ansitable wiki!

`ansitable` gets its name from the use of ANSI escape sequences to control the color, style and position of text on the screen. The command is encoded by a variable-length sequence that begins with an ESCape character (0x1b) hence the name "escape sequence".  These date back to the era of physical hardware terminals such as the [DEC VT100](https://en.wikipedia.org/wiki/VT100).  A long standardization process by ECMA (Europe) and ANSI (USA) followed and today these commands are pervasive standards (ANSI X3.64, ECA-48, ISO/IEC 6429) and supported by many terminal emulators and onscreen consoles. `ansitable` uses the Python `colored` packge to generate the appropriate escape sequences.

The package also makes use of [box drawing characters](https://en.wikipedia.org/wiki/Box-drawing_characters) which first appeared in the original IBM PC and other early PCs. Today these are standardized by a block of code points within the [Unicode](https://en.wikipedia.org/wiki/Unicode) character set

![box drawing character set](figs/blockchars.png)

(from [wikipedia](https://en.wikipedia.org/wiki/Box-drawing_characters))

and by judicious placement can be used to make nice looking tables.  These unicode characters are not strictly "ANSI", they are defined by the [Unicode Consortium](https://en.wikipedia.org/wiki/Unicode_Consortium) and is synchronised with ISO.IEC 10646 standard.


