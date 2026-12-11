---
title: Stable ABI for Free-Threaded Builds
publishDate: 2026-12-11
author: Petr Viktorin
tags: [c-api, free-threading]
published: true
slug: abi3t
---

As the CPython deputy developer in residence, I spend a lot of time doing small, unglamorous tasks, so that more of the fun stuff is left to volunteers. But, sometimes the Steering Council assigns me to a bigger task.
In 2025 and 2026, the big task was `abi3t`: Stable ABI for Free-Threaded Builds.

Everything about the feature is documented in [PEP 803](https://peps.python.org/pep-0803/), but there's a catch: the PEP assumes knowledge of Python's [C API](https://docs.python.org/3/c-api/index.html), so it isn't accessible to many Python programmers.
If that's you, and you'd like to know what's going on, read on! If you already know the difference between an API and an ABI, skip ahead to the [Python-specific section](#cpythons-abi).


## API

Let's start with a term that most programmers are familiar with: API, or *application programming interface*.

Python APIs are the modules, classes, functions and so on that a library (including Python's standard library and [builtins](https://docs.python.org/3/builtins/index.html)) provides for its users to call. It covers the public “surface” of a library: module structure, names, attributes, function signatures, but also usage requirements, visible functionality and backwards compatibility policies. For example, Python's APIs include a `math` module with a `cos` function, which you can call with one numeric argument, and get its cosine back as a `float`.
Since it's an *interface*, the API doesn't cover the library's internal details. As an API user, you don't need to care how a cosine is calculated, or exactly how long it will take.

Python has a backwards-compatibility policy, [PEP 387](https://peps.python.org/pep-0387/), which applies to “all public APIs”. Once you write a program using those APIs (and only those APIs, as documented), it should continue working in future versions of Python. If it does not, Python has “broken its API”. That's bad, but sometimes unfortunately necessary. The PEP specifies when breakage is allowed.


## ABI

Change one letter in API and you get a related term: ABI, the application *binary* interface.
This is also an interface, but where *API* is about the source code you write, the *ABI* is about the program that actually runs.

Part of what makes these terms confusing is that in Python, there's not much difference. Say you define a class like this:

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
```

Internally, each `Point` object you create will store an attribute dictionary with `x` and `y` entries[^4]. All attribute access goes through this dict.
You can freely add additional attributes or delete the existing ones. You can store any type of object, not just numbers. Of course, some of that will probably make other code misbehave—but when wielded responsibly, this kind of flexibility is very powerful.

It's also a major reason why Python programs tend to be slow.

Things are very different for compiled languages. A program written in C or Rust will not look up functions by name. Instead, it is compiled and linked before it runs. Its internal function and variable names get replaced by *offsets* (or direct memory addresses), and the names are thrown away[^3].
So, if a C++ program defines a `Point` class with `x` and `y` coordinates, the compiler might translate that to a 16-byte chunk of memory, and keep track of its internal structure:

```text
┌───────────────┬───────────────┐
│ x: 8 bytes    │ y: 8 bytes    │
└───────────────┴───────────────┘
```

Accesses to `x` get translated to accessing the first half of this chunk, and accesses to will `y` read/write the second half.
Compared to name-based lookup, this is some orders of magnitude faster, but it comes at the cost of flexibility. Any code that uses this class will be compiled the same way. If you decide that 8 bytes don't give you enough precision, or that this wastes too much memory and you want 4-byte values instead, any code that uses this class will need to be *recompiled* with the updated class definition:

```text
┌───────┬───────┐
│ x: 4B │ y: 4B │
└───────┴───────┘
```

If the `Point` class definition lives in a reusable library, you can't simply update that one library on a system: you need to recompile and reinstall everything that uses `Point`.

Such a change does not break the *API*: any source code that used `Point.y` can stay the same.[^2]
What's broken is the *ABI*: the interface between *compiled* programs.

Changing a field size, rearranging fields, or changing the meaning of the bits will break ABI. So will adding a field at the end. An array (equivalent of Python's tuple or list) puts objects next to each other, and `for` loops expect to find the next objects at a fixed offset from the previous one:

```text
╔═══════╤═══════╦═══════╤═══════╦═══════╤═══════╦═
║ x 0   │ y 0   ║ x 1   │ y 1   ║ x 2   │ y 2   ║ ...
╚═══════╧═══════╩═══════╧═══════╩═══════╧═══════╩═
```

The ABI can also be broken by changing a function's signature or name[^11].
However, changing a function's implementation—*how* it does its thing—generally doesn't break the ABI.
So, if you want an ABI that won't break, a good rule of thumb is to not expose any raw memory layouts, and instead wrap all operations on your objects in functions that only use such layouts internally.


## CPython's ABI

CPython can load compiled, or *native*, extensions, which can interact with Python code using the [Python/C API](https://docs.python.org/3/c-api/index.html), or just “C API”, so called because it's described in terms of (and was originally designed for) the C language.
Necessarily, CPython also provides a corresponding ABI.

Native extensions are often built for speed. To be fast, they need to be rather tightly coupled to some internal details of the interpreter, like memory offsets—the kind of details that CPython often needs to change for improvements and speedups.
To allow such improvements, CPython's public ABI can (and usually does) break with every 3.x.0 release. An extension compiled for Python 3.14.4 will be compatible with 3.14.8 or 3.14.2, but must be recompiled from source for Python 3.15.

This has some disadvantages.

For one, Python users commonly don't have a C compiler installed, so most extension authors need to compile, test and distribute their library for every feature version of Python (and every platform[^13]) they support. That can be a lot of files: for example, the [Markupsafe 3.0.4](https://pypi.org/project/MarkupSafe/3.0.4/#files) release contains 150 separate wheels. (20 platforms *times* 9 CPython versions, minus some unsupported combinations.)

Of course, we have access to reliable automation, sponsored storage & transfer (thanks to AWS, Fastly, and the other logos in PyPI's footer), and subsidized compute for compiling (thanks to GitHub &c.). As an extension author, you can set up [cibuildwheel](https://cibuildwheel.pypa.io/en/stable/) and watch it make, test and upload your 150 artefacts.

The second disadvantage is, admittedly, a rather niche one: it's hard to add a new platform to the ecosystem. For example, many libraries on PyPI aren't built for the Raspberry Pi. This prompted the [piwheels](https://www.piwheels.org/) project, which takes every native library on PyPI, compiles it for Raspberry Pi OS, and makes it available.
Less popular platforms … need to come with a C compiler installed.[^8]

The final disadvantage I'll talk about is most relevant to the CPython core team. When a new CPython release is prepared, there's a point in time—the first beta—when its ABI is finalized. That's when native extensions can start building and releasing artefacts for the new Python. It's also about two months until the final release, when the fancy logo is revealed, fanfares sound, and ideally, everyone's ready to switch.
That gives maintainers a two month window to prepare a new release. Or less, if they depend on another native extension and need to wait until *that* is ready.

As it turns out, volunteer maintainers don't like getting a two-month deadline every year.

Extensions that don't need top performance are hurt most. When you're exposing a C++ or Rust library to Python, you *need* to use the C API for “[glue code](https://en.wikipedia.org/wiki/Glue_code)”, and often you can tolerate a few extra CPU instructions per call.

For cases where the performance hit is acceptable, CPython provides a *Stable ABI*: a subset of the interface that's promised to not break. An extension compiled for Stable ABI of Python 3.12 will work with 3.13, 3.14, 3.15, and any later version—with no upper limit, until CPython devs break this promise.

To compile for Stable ABI, an extension must *only* use APIs for which CPython can promise long-term stability. There's a [big list](https://docs.python.org/3.15/c-api/stable.html#contents-of-limited-api) of those. Over the years, we refined rules about what can and can't get added, but we also learned that some of the APIs that have been sitting on the list for over a decade are problematic. Sometimes, keeping things stable blocks improvements to CPython.

The worst one of these is the `PyObject` structure.

## PyObject internals

The `PyObject` structure defines the memory layout of the Python object header. It has two pieces of data that every object needs: its reference count and type. Any additional data—a tuple's items, a `float`'s value, a GUI window's background colour—is stored after the header:

```text
╔═══════════════╦═══════════════╦────────────────────────────┐
║ ob_refcnt: 8B ║ ob_type: 8 B  ║ the object's own data ...  |
╚═══════════════╩═══════════════╩────────────────────────────┘
╰───────────────────────────────╯
            PyObject
```

*I'll talk about 64-bit (8-byte) platforms for simplicity; some ABI variants use different sizes.*

The reference count is the number of “things that need the object”.
Whenever a new reference is made—for example, an object is stored in a variable or a list—either CPython or an extension adds one to an 8-byte number at an 8-byte offset from where the object starts in memory.
When a reference is released, one gets subtracted from that number, and when it drops to zero, the object is no longer needed, and CPython will destroy it and recycle its memory.

The `PyObject` layout is essentially unchanged [since 1990](https://github.com/python/cpython/blob/85a5fbbdfea617f6cc8fae82c9e8c2b5c424436d/Include/object.h#L64-L65). When the Stable ABI was defined in 2009, it seemed safe to bet that it wouldn't need to change until Python 4.0 (which was then expected to come after 3.9, if not sooner).

That bet didn't pay off. In 2022, Python 3.12 introduced immortal objects, a major scalability improvement which would ideally require a single additional bit of information in every Python object. However, there's no bit available, and the memory layout is fixed, so [PEP 683](https://peps.python.org/pep-0683/) needed to get somewhat creative. The resulting implementation is somewhat fragile (we're still finding related bugs), but it works.

Then in 2023, Sam Gross introduced [free threading](https://docs.python.org/3/howto/free-threading-python.html), a feature I assume you've heard of.

Free-threaded CPython needed an overhaul of reference counting; adjusting a refcount was not enough. The `PyObject` structure needed to change, which means the Stable ABI would break.

There are a few other ways in which free-threading's changes `PyObject` would breaks Stable ABI extensions:

- `PyObject` needs to be *bigger*, breaking extensions that define their own types and want to find “their” data after an object's header, at an 16-byte offset. [PEP 697](https://peps.python.org/pep-0697/) provides ways to deal with this[^17].
- Module definitions also had fixed memory layout based on `PyObject` . [PEP 793](https://peps.python.org/pep-0793/) deals with that.

`PyObject` was Stable ABI's biggest wart. We knew that for some time, even before free threading. The good news is that other known warts aren't *nearly* this big: once we deal with `PyObject`, we can bet that the rest of the Stable ABI can stay stable for another decade or two.[^18]

## The new Stable ABI

This where [PEP 803](https://peps.python.org/pep-0803/) comes in.
In Python 3.15, instead of a Stable ABI, we now have *two* Stable ABIs[^19].

The existing one, now officially named `abi3` after its wheel/filename tag, works as before—except its promise now only applies to *non-free-threading* builds of CPython (which might eventually be discontinued even before Python 4.0). That means we technically broke the promise. Sorry for that!

The new one, named `abi3t` in the fine tradition of stamping free-threading builds with a *-t*, doesn't include the `PyObject` memory layout (and a few more related items). This makes it compatible with both free-threading and non-free-threading builds, so wheels built for it use a combined `abi3.abi3t` tag.
The downside of `abi3t` is that existing extensions need source code changes if they want to target it—and the changes can be significant, especially for libraries that define extension classes.

For many extensions, those changes are too much work for the benefit. That's fine: they can still use the CPython's general (non-Stable) public ABI. To support free-threading Python, they need to compile twice per Python version (see the aforementioned [Markupsafe 3.0.4](https://pypi.org/project/MarkupSafe/3.0.4/#files) for an example). Or they can continue to only support non-free-threading builds, like [PySide6](https://pypi.org/project/PySide6/6.12.1/#files).

## Further reading


For more details and context, see Nathan Goldbaum's blog, [What Every Python Developer Should Know About the CPython ABI](https://labs.quansight.org/blog/python-abi-abi3t).
And for technical information, read [PEP 803](https://peps.python.org/pep-0803/). Hopefully, you'll now be able to follow it!

## The future

Python 3.15's `abi3t` is the first iteration.
“Stable” doesn't mean “fixed”: Python 3.16 can expand it with new APIs for extensions to use. Hopefully, this will make the trade-offs tip in Stable ABI's favour for more and more extensions, and (more importantly) extension generators and frameworks, like [Cython](https://cython.org/) or [nanobind](https://nanobind.readthedocs.io/en/latest/).

## Thanks

I'd like to thank Nathan Goldbaum for checking ecosystem compatibility and porting several libraries to `abi3t`; Steve Dower for [competing ideas](https://peps.python.org/pep-0809/); Paul Moore and Ralf Gommers for evaluating the packaging aspects; Victor Stinner for paving the way to a Stable ABI; Guido for campaigning against the confusing term “Limited API”; and all others who joined the long PEP discussions.

I'd also like to thank [Bloomberg Engineering](https://www.bloomberg.com/company/what-we-do/engineering-cto/) for sponsoring my role as Deputy Core Developer in Residence at the Python Software Foundation.


[^2]: If Python defined `Point`, then PEP 387 (the backwards compatibility policy) would not apply.
[^3]: They typically get saved in separate *debug information*, in case you later need to know the original name for a given memory address. You need an external debugger to interpret that information.
[^4]: Unless the `__init__` call didn't happen yet. Or was skipped entirely.
[^8]: And a Rust compiler. And a Fortran compiler. And so on.
[^11]: Unlike with data structures, functions names aren't always compiled away; the linker can look them up by name.
[^13]: Platform ABIs are different. 32-bit and 64-bit platforms use different amounts of memory for a basic “number”. Binary formats or the way functions are called differ between Linux, Windows and macOS. And so on.
[^17]: Unfortunately, PEP 697's API was designed for specialized use cases, not for *everything* an extension does, so some improvements in this area are still necessary. Its advantage is that it's been implemented since Python 3.12, so many extensions can switch to it immediately.
[^18]: Or at least, it shouldn't need *abrupt* changes. At least according to *my* crystal ball.
[^19]: Two for each platform, so technically there's an unlimited number of them, with 42 being [officially supported](https://peps.python.org/pep-0011/#support-tiers).
