Please add stuff here as you notice it, and especially if you've done it.  
[Status](Status) lists currently supported things.

- Modern APIs
  - [x] C99
  - [ ] modern posix: depends on TLS for errno

- C99 language
  - [ ] `bool`: #73
  - [x] `//` comments: #38
  - [x] variadic macros: #23
  - [ ] compound literals
  - [ ] VLAs
  - [ ] inline variable declarations

- C++ language
  - [ ] C++03 value initialization

- libc support for modern versions
  - [x] glibc 2.31, 2.31

- OS porting
  - [x] Linux/amd64 multilibs
  - [ ] NetBSD - depends on `__RENAME` for headers: #69
  - [ ] FreeBSD/i386: Currently up to 10.4
  - [ ] FreeBSD/amd64 multilibs

- Target architectures:
  - [x] remove per-OS trans binaries, move all flags to runtime
  - [x] build codegen for all architectures
  - [ ] amd64 (special because 32-bit x86 is there already)
  - [ ] llvm
  - [ ] wasm

- Merging over code from branches:
  - [ ] `tendra4minix`
  - [ ] `ten15.org`
