# Status

See [Porting TenDRA to Different Operating Systems](http://www.tendra.org/osdep-porting) for guidance on what's involved for adding support for new platforms.

## Languages

|Language|Status|
|:--|:--|
|Traditional (pre-ANSI) C|Informal|
|ANSI C89/ISO C90|Complete|
|C++98|Complete|
|ISO C99|WIP|
|Ada|EOL'd (see the ten15.org branch)|

## Base APIs

|Name|Standard|Subset|
|:--|:--|:--|
|[c/c89-fs](https://github.com/tendra/tendra/tree/main/tspec/base/c/c89-fs)|ANSI X3.159 / ISO/IEC 9899:1990|Freestanding|
|[c/c89](https://github.com/tendra/tendra/tree/main/tspec/base/c/c89)|ANSI X3.159 / ISO/IEC 9899:1990|Hosted|
|[c/c95](https://github.com/tendra/tendra/tree/main/tspec/base/c/c95)|ISO/IEC 9899:1990|Hosted + ISO/IEC 9899/AMD1:1995|
|[c/c99-fs](https://github.com/tendra/tendra/tree/main/tspec/base/c/c99-fs)|ISO/IEC 9899:1999+TC1+TC2+TC3|Freestanding|
|[c/c99](https://github.com/tendra/tendra/tree/main/tspec/base/c/c99)|ISO/IEC 9899:1999+TC1+TC2+TC3|Hosted|
|[cae/acse-xap](https://github.com/tendra/tendra/tree/main/tspec/base/cae/acse-xap)|X/Open CAE ACSE/Presentation Services API (XAP), 1991||
|[cae/dtp-xa](https://github.com/tendra/tendra/tree/main/tspec/base/cae/dtp-xa)|X/Open CAE Distributed Transaction Processing: XA ,1991||
|[cae/xcurses4v2](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xcurses4v2)|X/Open Curses Issue 4, Version 2||
|[cae/xns4-ar](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xns4-ar)|X/Open CAE XNS Issue 4|IP Address Resolution Headers|
|[cae/xns4-socket](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xns4-socket)|X/Open CAE XNS Issue 4|Sockets Headers|
|[cae/xns4-xti](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xns4-xti)|X/Open CAE XNS Issue 4|Headers and Definitions for XTI|
|[cae/xns5-ar](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xns5-ar)|X/Open CAE XNS Issue 5|IP Address Resolution Headers|
|[cae/xns5-socket](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xns5-socket)|X/Open CAE XNS Issue 5|Sockets Headers|
|[cae/xns5-xti](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xns5-xti)|X/Open CAE XNS Issue 5|Headers and Definitions for XTI|
|[cae/xpg3](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xpg3)|X/Open Portability Guide Issue 3||
|[cae/xsh4-base](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xsh4-base)|X/Open CAE XSH Issue 4|System Interfaces and Headers|
|[cae/xsh4-clb](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xsh4-clb)|X/Open CAE XSH Issue 4|POSIX2 C-Language Binding|
|[cae/xsh4-crypt](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xsh4-crypt)|X/Open CAE XSH Issue 4|Encryption|
|[cae/xsh4-i18n](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xsh4-i18n)|X/Open CAE XSH Issue 4|Enhanced Internationalisation|
|[cae/xsh4-shm](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xsh4-shm)|X/Open CAE XSH Issue 4|Shared Memory|
|[cae/xsh4v2-base](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xsh4v2-base)|X/Open CAE XSH Issue 4 Version 2|System Interfaces and Headers|
|[cae/xsh4v2-clb](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xsh4v2-clb)|X/Open CAE XSH Issue 4 Version 2|POSIX2 C-Language Binding|
|[cae/xsh4v2-crypt](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xsh4v2-crypt)|X/Open CAE XSH Issue 4 Version 2|Encryption|
|[cae/xsh4v2-i18n](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xsh4v2-i18n)|X/Open CAE XSH Issue 4 Version 2|Enhanced Internationalisation|
|[cae/xsh4v2-shm](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xsh4v2-shm)|X/Open CAE XSH Issue 4 Version 2|Shared Memory|
|[cae/xsh4v2-unix](https://github.com/tendra/tendra/tree/main/tspec/base/cae/xsh4v2-unix)|X/Open CAE XSH Issue 4|UNIX|
|[posix/posix](https://github.com/tendra/tendra/tree/main/tspec/base/posix/posix)|IEEE Std 1003.1-1988||
|[posix/posix1](https://github.com/tendra/tendra/tree/main/tspec/base/posix/posix1)|ISO/IEC 9945-1:1990||
|[posix/posix2](https://github.com/tendra/tendra/tree/main/tspec/base/posix/posix2)|ISO/IEC 9945-2:1993||
|[svid/svid3](https://github.com/tendra/tendra/tree/main/tspec/base/svid/svid3)|System V Interface Definition 3rd edition||

## Extension APIs

|Name|Standard|Subset|
|:--|:--|:--|
|[bsd_extn](https://github.com/tendra/tendra/tree/main/tspec/base/bsd_extn)|BSD extension API (ad hoc)|
|[gcc](https://github.com/tendra/tendra/tree/main/tspec/base/gcc)|gcc SPEC test API (ad hoc)|
|[motif/1_2](https://github.com/tendra/tendra/tree/main/tspec/base/motif/1_2)|IEEE Std 1295-1993|MTE|
|[x5/aw](https://github.com/tendra/tendra/tree/main/tspec/base/x5/aw)|X11 Release 5|Xlib+Xt+Xmu+Xaw|
|[x5/ext](https://github.com/tendra/tendra/tree/main/tspec/base/x5/ext)|X11 Release 5|Extensions|
|[x5/lib](https://github.com/tendra/tendra/tree/main/tspec/base/x5/lib)|X11 Release 5|Library|
|[x5](https://github.com/tendra/tendra/tree/main/tspec/base/x5)|X11 Release 5|X Protocol|
|[x5/mit](https://github.com/tendra/tendra/tree/main/tspec/base/x5/mit)|X11 Release 5|MIT Implementation|
|[x5/mu](https://github.com/tendra/tendra/tree/main/tspec/base/x5/mu)|X11 Release 5|Miscellaneous Utilities|
|[x5/proto](https://github.com/tendra/tendra/tree/main/tspec/base/x5/proto)|X11 Release 5|Protocol Extension|
|[x5/t](https://github.com/tendra/tendra/tree/main/tspec/base/x5/t)|X11 Release 5|Intrinsics Toolkit|

## Operating Systems

Linux, FreeBSD and OpenBSD have the best support at the moment.
The libc version matters.
See [shared/mk/tendra.makedefs.mk](https://github.com/tendra/tendra/blob/main/shared/mk/tendra.makedefs.mk)

Toolchains: [osdep/toolchain/](https://github.com/tendra/tendra/tree/main/osdep/toolchain)

ABI components: [osdep/abi/](https://github.com/tendra/tendra/tree/main/osdep/abi)

libc: [osdep/machines](https://github.com/tendra/tendra/tree/main/osdep/machines)

## Architectures

See [trans(1)](http://www.tendra.org/trans.1/) for flags.

|Translator|Source|Bits|Architecture|
|:--|:--|:--|:--|
|trans.alpha|[/trans/src/alpha](https://github.com/tendra/tendra/tree/main/trans/src/alpha)|64|Alpha AXP 21064
|trans.hppa|[/trans/src/hppa](https://github.com/tendra/tendra/tree/main/trans/src/hppa)|32|HP PA-RISC
|trans.m68k|[/trans/src/m68k](https://github.com/tendra/tendra/tree/main/trans/src/m68k)|32|Motorola 680x0
|trans.mips|[/trans/src/mips](https://github.com/tendra/tendra/tree/main/trans/src/mips)|32|R3000 MIPS
|trans.power|[/trans/src/power](https://github.com/tendra/tendra/tree/main/trans/src/power)|32|PPC 601 / POWER2
|trans.sparc|[/trans/src/sparc](https://github.com/tendra/tendra/tree/main/trans/src/sparc)|32|Sun SPARC
|trans.x86|[/trans/src/x86](https://github.com/tendra/tendra/tree/main/trans/src/x86)|32|Intel 80x86

Code generation for each architecture is in
[/trans](https://github.com/tendra/tendra/tree/main/trans/src),
one trans binary per architecture.

The code generation effectively always cross-compiles;
you can build and run any of them regardless of your machine's architecture.

## Debugging symbols

CodeView, stabs, stabsx, xdb, DWARF1 and DWARF2.
What's available depends on the architecture.
See [/trans/src/common/main/flags.c](https://github.com/tendra/tendra/tree/main/trans/src/common/main/flags.c)
