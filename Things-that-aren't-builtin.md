Things you might expect to be hardcoded in the source, but aren't.  
These are all configurable at runtime.

- *Number of bits in each integer type,* and the bounds for their ranges.  
  (I don't mean the header <limits.h>, I mean the compiler itself)  
  Defined in a .pf configuration file.
  See [Portability Table](http://www.tendra.org/tdfc2-config/#S5.1) and [tdfc2portability(5)](http://www.tendra.org/tdfc2portability.5/)
- *Source character set to execution character set mapping* (these needn't be the same!)  
  Defined in a .map configuration file.
  See [tdfc2charset(5)](http://www.tendra.org/tdfc2charset.5/)
- *Language dialect options* (mostly about syntax).  
  Controlled by pragmas prepended from a header.
- *Types for integer literals*  
   See [Specifying integer literal types](http://www.tendra.org/tdfc2-config/#S5.2).
- *Type promotion*  
  See [Integer promotion rules](http://www.tendra.org/tdfc2-tchk/#S2.1)
- *Strictness, warnings, errors etc*  
  Controlled by pragmas prepended from a header.
- *API specs*  
  This is a big thing. See [Portability](http://www.tendra.org/tdf-guide/#S1)
- ABI and other codegen things.  
  See [/osdep/abi](https://github.com/tendra/tendra/tree/main/osdep/abi)
- [tcc(1)](http://www.tendra.org/tcc.1) environments.  
  The syntax is documented in [tccenv(5)](http://www.tendra.org/tccenv.5)


## How things run

Usually the tcc(1) CLI interface will pass along all these options for you.
The code for them is in [/tcc/startup/](https://github.com/tendra/tendra/tree/main/tcc/startup).
The tcc(1) frontend just runs a bunch of programs for you - you can see what it's doing with `tcc -dry`.
On my system that looks like:
```; ./obj.when-bootstrap/bin/tcc -dry hello.c
/home/kate/gh/tendra/obj.when-bootstrap/libexec/tdfc2 \
  -O -n /home/kate/gh/tendra/obj.when-bootstrap/lib/tcc/startup/bounds/c89.pf \
  -f/home/kate/gh/tendra/obj.when-bootstrap/lib/tcc/startup/lang/c89.h \
  -f/home/kate/gh/tendra/obj.when-bootstrap/lib/tcc/startup/modes/Xc.h \
  -f /tmp/tcc-DFV5QDHACH/tcc_startup.h \
  -Nc89:/home/kate/gh/tendra/obj.when-bootstrap/share/tspec/TenDRA/include/c89.api \
  -Nsubset:/home/kate/gh/tendra/obj.when-bootstrap/share/tspec/TenDRA/subset \
  -I/home/kate/gh/tendra/obj.when-bootstrap/lib/tcc/startup/modes \
  hello.c /tmp/tcc-DFV5QDHACH/hello.j
/home/kate/gh/tendra/obj.when-bootstrap/bin/tld \
  -L/home/kate/gh/tendra/obj.when-bootstrap/lib/tcc/api \
  -L/home/kate/gh/tendra/obj.when-bootstrap/lib/tcc/lpi \
  -L/home/kate/gh/tendra/obj.when-bootstrap/lib/tcc/map \
  -L/home/kate/gh/tendra/obj.when-bootstrap/lib/tcc/sys \
  -lc89 -ltdfc2 -lc -ltdi -ldep -labi \
  -o /tmp/tcc-DFV5QDHACH/hello.t /tmp/tcc-DFV5QDHACH/hello.j
/home/kate/gh/tendra/obj.when-bootstrap/libexec/trans.x86 \
  -Oa -Ha -Xs -Ba-mt -O-s -Sgas \
  /tmp/tcc-DFV5QDHACH/hello.t /tmp/tcc-DFV5QDHACH/hello.s
/usr/bin/as -32 -o /tmp/tcc-DFV5QDHACH/hello.o /tmp/tcc-DFV5QDHACH/hello.s
/usr/bin/ld -O1 -m elf_i386 -L /lib32 -o a.out -dynamic-linker \
  /lib/ld-linux.so.2 /usr/lib/i386-linux-gnu/crt1.o /usr/lib/i386-linux-gnu/crti.o \
  /tmp/tcc-DFV5QDHACH/hello.o \
  -L/home/kate/gh/tendra/obj.when-bootstrap/lib/tcc/sys -lint64 -lc /usr/lib/i386-linux-gnu/crtn.o
/bin/rm /tmp/tcc-DFV5QDHACH/tcc_startup.h
/bin/rm -r /tmp/tcc-DFV5QDHACH
```

You can run all these by hand, there's nothing special about tcc running them for you.

- tdfc2 is the C compiler. It's reading hello.c and producing a portable TDF _capsule_, hello.j
- tld is the TDF linker. Here it's linking hello.j with -lc89 and -lc to bring in the C API and supporting machine-dependent language definitions, and producing a target-dependent TDF capsule, hello.t
- trans.x86 translates hello.t to assembly (in this case, 32-bit x86)
- the system's as(1) and ld(1) are per usual

tdfc2, tld and trans.x86 are all being passed a bunch of options.
You can pass options to the C compler by `tcc -Wc,...` much in the same way that `tcc -Wl,...`
will pass options to ld.

`tdfc2 -f <file>` prepends a header, much like if you'd used `#include` in your source.
`tdfc2 -n .../c89.pf`

trans.x86 is being invoked here to produce x86 assembly. You could have tcc run one of the other
trans.* binaries to produce assembly for another architecture instead, by `tcc -E...`
You can pass options to trans by `tcc -Wt,...`


## C/C++ configuration

tdfc2 has a lot of controllable surface area, both by command-line flags and pragmas.
Two main documents to check out:
- [C/C++ Producer Configuration](http://www.tendra.org/tdfc2-config) - about configuring the language dialect and behaviour
- [C/C++ Checker Reference Manual](http://www.tendra.org/tdfc2-tchk) - about configuring strictness for warnings and errors

In particular note there's no analogue to gcc/clang's many -Wall, -Wsuchandsuch options.
Rather, the "strictness" modes just bring in various pragmas, and these pragmas
set diagnostics for various situations to either warn or error.
For example (from [tcc/starup/modes/Xp.h](https://github.com/tendra/tendra/tree/main/tcc/startup/modes/Xp.h):
```c
#pragma TenDRA implicit function declaration warning
#pragma TenDRA function pointer as pointer disallow
#pragma TenDRA unreachable code warning
```

This allows for other places to set pragmas too. For example, ANSI standard C does not
require that object pointers and function pointers share the same representation,
but POSIX does.
So in [/tspec/env/posix](https://github.com/tendra/tendra/tree/main/tspec/env/posix) the 
posix API allows this by setting a pragma, as if you had passed it on the command
line when running tcc:
```
/*
 * POSIX mandates that function pointers share the same representation
 * as object pointers. The new scope avoids conflicts with -Xp.
 */
+FLAG   "--@D#pragma@TenDRA@begin\n"
+FLAG   "--@D#pragma@TenDRA@function@pointer@as@pointer@allow\n"
```

The full syntax for the `#pragma` directive is listed
in [tdfc2pragma(5)](http://www.tendra.org/tdfc2pragma.5/),
and [The Pragma Token Syntax](http://www.tendra.org/tdfc2-pragmatoken) for
complete documentation.

## API specifications

You might expect the C compiler to pick up definitions for API things from your libc headers.
It doesn't. The C compiler is completely unaware of the libc headers.
Instead, it runs on abstract definitions for APIs. These are provided by a system
called [tspec(1)](http://www.tendra.org/tspec.1).

```
; grep size_t obj.when-bootstrap/obj/tspec/share/TenDRA/subset/c89.api/size_t.h
#pragma token VARIETY unsigned size_t # size_t
```
`unsigned` here isn't the C type. Rather,
in [the pragma token syntax](http://www.tendra.org/tdfc2-pragmatoken)
it means _an_ unsigned integral type, but not specifically which one.

This is how the C standard defines `size_t`. ANSI C89 §4.1.5:
> `size_t` which is the unsigned integral type of the result of the `sizeof` operator

This portable idea of `size_t` is carried through the IR
(called [TDF](http://www.tendra.org/tdf-guide/#S2)),
and that's how the C frontend is unaware of the exact type.

This concept applies to everything in an API.
See [the TDF Guide chapter on Portability](http://www.tendra.org/tdf-guide/#S1) for more.