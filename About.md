# About

TenDRA is a compiler framework for _architecture neutral_
representation of compiled programs. It provides a C and C++
front-end. Original development was undertaken under
[Crown Copyright](https://github.com/tendra/tendra/blob/main/shared/copyright/COPYING.dera-cc); current development is [BSD licenced](https://github.com/tendra/tendra/blob/main/shared/copyright/COPYING.tendra-bsd3).
It's mostly written in C.

TenDRA is based on the following principle:

> If a program is written to conform to an abstract
> API specification, then that program will be portable to any
> machine which implements the API specification correctly.

This keeps a separation of the frontend and code generation in a way that isn't
enforced for other compilers, bringing conformance checking for API use,
and strict error reporting on portability for language features.

That's the essence of what TenDRA is about; see the chapters on
[TDF and Portability](http://www.tendra.org/tdf-guide/#S1) in the TDF Guide
for details and some of the implications of this approach.

<!--
Here's how it looks in practice:

TODO: quick tour

<pre>TODO: something interesting, -Yansi, -Yposix</pre>

There's a <a href="#">blog post about this</a> if you like
this sort of thing.
-->

## Goals

The goals of the TenDRA project are:

- To continuously _produce correct code_,

- to _ensure code correctness_ through various means,

- to continuously improve the performance of the compiler and
resulting code, _unless it would jeopardise the points above_.

<!--
See the <a href="#">Status page</a> for supported platforms and features.
-->

## Get Involved

Getting your feet wet is pretty easy;
[check out the code](https://github.com/tendra/tendra/blob/main/),
come and find us on IRC (`#tendra` on [Freenode](https://freenode.net/)),
and discuss development suggestions [on open issues](https://github.com/tendra/tendra/issues).

See the [Help](Help) page especially. Thank you!