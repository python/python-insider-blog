---
title: Python 3.15.3 and 3.14.11 are out
publishDate: '2026-12-08'
author: Hugo van Kemenade
description: 'Get yer bug fixes'
tags:
  - releases
published: true
---

<img width="600" style="height: auto" src="https://hugovk.dev/python-3.15.png" alt="Python 3.15 logo: a purple heart with &quot;3.15&quot; in blue and yellow, flanked by a blue and a yellow snake, with lightning bolts, pink clouds and laurel branches, framed by the release's headline features">

## Python 3.15.3 is now available
[python.org/downloads/release/python-3153/](https://www.python.org/downloads/release/python-3153/)

### This is the third maintenance release of Python 3.15

Python 3.15.3 is the third maintenance release of 3.15, containing around 423 bugfixes, build improvements and documentation changes from 169 contributors since 3.15.2.


### Major new features of the 3.15 series, compared to 3.14

Some of the major new features and changes in Python 3.15 are:

#### Interpreter improvements

* [PEP 810](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-lazy-imports): Explicit lazy imports for faster startup times
* [PEP 814](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-frozendict): Add `frozendict` built-in type
* [PEP 661](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-sentinel): Add `sentinel` built-in type
* [PEP 798](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-unpacking-in-comprehensions): Unpacking in comprehensions
* [PEP 686](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-utf8-default): Python now uses UTF-8 as the default encoding
* [PEP 829](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-startup-files): Package startup configuration files
* The [experimental JIT compiler](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-jit) has been significantly upgraded, with 7-8% geometric mean performance improvement on x86-64 Linux over the standard interpreter, and 11-12% speedup on AArch64 macOS over the tail-calling interpreter
* [Improved error messages](https://docs.python.org/3/whatsnew/3.15.html#improved-error-messages)

#### Significant improvements in the standard library

* [PEP 799](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-sampling-profiler): Tachyon: High frequency statistical sampling profiler
* [PEP 799](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-profiling-package): A dedicated profiling package for organizing Python profiling tools
* [More color](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-more-color)

#### New typing features

* [PEP 728](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-typeddict): `TypedDict` with typed extra items
* [PEP 747](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-typeform): Annotating type forms with `TypeForm`
* [PEP 800](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-disjoint-base): Disjoint bases in the type system

#### C API improvements

* [PEP 803, 820, 793](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-abi3t): Stable ABI for free-threaded builds and related C API
* [PEP 782](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-pybyteswriter): A new `PyBytesWriter` C API to create a Python bytes object
* [PEP 788](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-c-api-interpreter-finalization): Protection against finalization in the C API

#### Build changes

* [PEP 831](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-frame-pointers): Frame pointers are enabled by default for improved system-level observability

#### Release changes

* The official Windows 64-bit binaries now [use the tail-calling interpreter](https://docs.python.org/3/whatsnew/3.15.html#whatsnew315-windows-tail-calling-interpreter)
* The official macOS binaries now install free-threading support by default

For more details on the changes to Python 3.15, see [What’s new in Python 3.15](https://docs.python.org/3/whatsnew/3.15.html).


#### Incompatible changes, removals and new deprecations

* [Incompatible changes](https://docs.python.org/3/whatsnew/3.15.html#incompatible-changes)
* Python [removals](https://docs.python.org/3/whatsnew/3.15.html#removed) and [deprecations](https://docs.python.org/3/whatsnew/3.15.html#deprecated)
* C API [removals](https://docs.python.org/3/whatsnew/3.15.html#removed-c-apis) and [deprecations](https://docs.python.org/3/whatsnew/3.15.html#deprecated-c-apis)
* Overview of all [pending deprecations](https://docs.python.org/3/deprecations/index.html)



<img width="538" style="height: auto" src="https://hugovk.dev/python-3.14.png" alt="Two snakes enjoying a pie with 3.14 on the top and π crimping">

## Python 3.14.11 is now available
[python.org/downloads/release/python-31411/](https://www.python.org/downloads/release/python-31411/)

### This is the 11th maintenance release of Python 3.14

Python 3.14.11 is the 11th maintenance release of 3.14, containing around 362 bugfixes, build improvements and documentation changes from 155 contributors since 3.14.10.


### Major new features of the 3.14 series, compared to 3.13

Some of the major new features and changes in Python 3.14 are:

#### New features

* [PEP 779](https://docs.python.org/3/whatsnew/3.14.html#whatsnew314-free-threaded-now-supported): Free-threaded Python is officially supported
* [PEP 649](https://docs.python.org/3/whatsnew/3.14.html#whatsnew314-deferred-annotations): The evaluation of annotations is now deferred, improving the semantics of using annotations.
* [PEP 750](https://docs.python.org/3/whatsnew/3.14.html#pep-750-template-string-literals): Template string literals (t-strings) for custom string processing, using the familiar syntax of f-strings.
* [PEP 734](https://docs.python.org/3/whatsnew/3.14.html#pep-734-multiple-interpreters-in-the-standard-library): Multiple interpreters in the stdlib.
* [PEP 784](https://docs.python.org/3/whatsnew/3.14.html#pep-784-zstandard-support-in-the-standard-library): A new module `compression.zstd` providing support for the Zstandard compression algorithm.
* [PEP 758](https://docs.python.org/3/whatsnew/3.14.html#pep-758-allow-except-and-except-expressions-without-brackets): `except` and `except*` expressions may now omit the brackets.
* [Syntax highlighting in PyREPL](https://docs.python.org/3/whatsnew/3.14.html#whatsnew314-pyrepl-highlighting), and support for color in [unittest](https://docs.python.org/3/whatsnew/3.14.html#whatsnew314-color-unittest), [argparse](https://docs.python.org/3/whatsnew/3.14.html#whatsnew314-color-argparse), [json](https://docs.python.org/3/whatsnew/3.14.html#whatsnew314-color-json) and [calendar](https://docs.python.org/3/whatsnew/3.14.html#whatsnew314-color-calendar) CLIs.
* [PEP 768](https://docs.python.org/3/whatsnew/3.14.html#pep-768-safe-external-debugger-interface): A zero-overhead external debugger interface for CPython.
* [UUID versions 6-8](https://docs.python.org/3/whatsnew/3.14.html#uuid) are now supported by the `uuid` module, and generation of versions 3-5 are up to 40% faster.
* [PEP 765](https://docs.python.org/3/whatsnew/3.14.html#pep-765-control-flow-in-finally-blocks): Disallow `return`/`break`/`continue` that exit a `finally` block.
* [PEP 741](https://docs.python.org/3/whatsnew/3.14.html#whatsnew314-capi-config): An improved C API for configuring Python.
* A [new type of interpreter](https://docs.python.org/3/whatsnew/3.14.html#whatsnew314-tail-call-interpreter). For certain newer compilers, this interpreter provides significantly better performance. Opt-in for now, requires building from source.
* [Improved error messages.](https://docs.python.org/3/whatsnew/3.14.html#improved-error-messages)
* [Builtin implementation of HMAC](https://docs.python.org/3/whatsnew/3.14.html#hmac) with formally verified code from the HACL* project.
* A [new command-line interface](https://docs.python.org/3/whatsnew/3.14.html#asyncio-introspection-capabilities) to inspect running Python processes using asynchronous tasks.
* The pdb module now supports [remote attaching to a running Python process](https://docs.python.org/3/whatsnew/3.14.html#pdb).

For more details on the changes to Python 3.14, see [What’s new in Python 3.14](https://docs.python.org/3/whatsnew/3.14.html).


#### Build changes

* [PEP 761](https://docs.python.org/3/whatsnew/3.14.html#whatsnew314-no-more-pgp): Python 3.14 and onwards no longer provides PGP signatures for release artifacts. Instead, Sigstore is recommended for verifiers.
* Official macOS and Windows release binaries include an [*experimental* JIT compiler](https://docs.python.org/3/whatsnew/3.14.html#whatsnew314-jit-compiler).
* Official [Android binary releases](https://docs.python.org/3/whatsnew/3.14.html#whatsnew314-build-changes) are now available.


#### Incompatible changes, removals and new deprecations

* [Incompatible changes](https://docs.python.org/3/whatsnew/3.14.html#incompatible-changes)
* Python [removals](https://docs.python.org/3/whatsnew/3.14.html#removed) and [deprecations](https://docs.python.org/3/whatsnew/3.14.html#deprecated)
* C API [removals](https://docs.python.org/3/whatsnew/3.14.html#removed-c-apis) and [deprecations](https://docs.python.org/3/whatsnew/3.14.html#deprecated-c-apis)
* Overview of all [pending deprecations](https://docs.python.org/3/deprecations/index.html)


## Python install manager

The installer we offer for Windows is being replaced by our new install manager, which can be installed from [the Windows Store](https://apps.microsoft.com/detail/9NQ7512CXL7T) or from its [download page](https://www.python.org/downloads/latest/pymanager/). See [our documentation](https://docs.python.org/3/using/windows.html) for more information. The JSON file available for download contains the list of all the installable packages available as part of this release, including file URLs and hashes, but is not required to install the latest release. The traditional installer will remain available throughout the 3.14 and 3.15 releases.


## More resources

* [Online documentation](https://docs.python.org/3/)
* [PEP 745](https://peps.python.org/pep-0745/), 3.14 release schedule
* [PEP 790](https://peps.python.org/pep-0790/), 3.15 release schedule
* Report bugs at [github.com/python/cpython/issues](https://github.com/python/cpython/issues)
* [Help fund Python directly](https://www.python.org/psf/donations/python-dev/) (or via [GitHub Sponsors](https://github.com/sponsors/python)) and support [the Python community](https://www.python.org/psf/donations/)


## And now for something completely different

The volume of a pizza of radius *z* and thickness *a* is *pi* ⋅ *z* ⋅ *z* ⋅ *a*.


## Enjoy the new releases

Thanks to all of the many volunteers who help make Python development and these releases possible! Please consider supporting our efforts by volunteering yourself or through organisation contributions to the [Python Software Foundation](https://www.python.org/psf-landing/).

[Happy](https://www.youtube.com/watch?v=tgL7vXpKUkw)
[Sibelius](https://www.youtube.com/watch?v=sOenFghSWTg)
[Day](https://www.youtube.com/watch?v=ymNFyxvIdaM),
[the](https://www.youtube.com/watch?v=y6120QOlsfU)
[day](https://www.youtube.com/watch?v=1VuRb5m5mCM)
[of](https://www.youtube.com/watch?v=gAh9NRGNhUU)
[Finnish](https://www.youtube.com/watch?v=spHjMk8srys)
[music](https://www.youtube.com/watch?v=l6rS8Dv5g-8),

Your release team,
<br>Hugo van Kemenade
<br>Ned Deily
<br>Steve Dower
