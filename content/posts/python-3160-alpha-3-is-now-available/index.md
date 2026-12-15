---
title: Python 3.16.0 alpha 3 is now available
publishDate: '2026-12-15'
author: Savannah Ostrowski
description: 'This is an early developer preview of Python 3.16 https://www.python.org/downloads/release/python-3160a3/ Major new features of the 3.16 series, compared to ...'
tags:
  - releases
published: true
---

**This is an early developer preview of Python 3.16**

[python.org/downloads/release/python-3160a3/](https://www.python.org/downloads/release/python-3160a3/)

## What’s new in Python 3.16?

Python 3.16.0a3 is the third of seven planned alphas (and if everything goes to plan, the last Python 3.16 release of 2026!). It includes new features, bug fixes, and performance improvements to test.

Python 3.16 is still in development. Features can be added until beta 1 on May 4, 2027, and may be modified or removed until the first release candidate on July 27, 2027. The final release is planned for October 5, 2027. This preview is intended for testing and is not recommended for production use.

Here are a few highlights from Python 3.16 so far, compared with 3.15.

* [None-coalescing operator `??` (PEP 824)](https://docs.python.org/3.16/whatsnew/3.16.html#whatsnew316-none-coalescing-operator). New in alpha 3, `value ?? fallback` uses `fallback` only if `value` is `None`.
* [More expressive regular expressions](https://docs.python.org/3.16/whatsnew/3.16.html#whatsnew316-re-set-operations-and-unicode-properties). The `re` module now supports nested character sets, set operations such as intersection and difference, and matching characters by Unicode properties, such as uppercase letters.
* [Faster startup](https://docs.python.org/3.16/whatsnew/3.16.html#whatsnew316-interpreter-startup). Python starts faster, and several common operations have been optimized, including garbage collection and the construction of built-in objects.
* [Faster UUID generation](https://docs.python.org/3.16/whatsnew/3.16.html#whatsnew316-uuid-optimizations). `uuid4()` and `uuid7()` now have C implementations, making generation about 15-30x faster than the pure Python implementations in microbenchmarks.
* [Improved error messages](https://docs.python.org/3.16/whatsnew/3.16.html#whatsnew316-improved-error-messages)
* [Encrypted Client Hello](https://docs.python.org/3.16/whatsnew/3.16.html#whatsnew316-ssl-ech). The `ssl` module adds support for ECH when built with OpenSSL 4.0 or later.
* [Build support for more Apple platforms](https://docs.python.org/3.16/whatsnew/3.16.html#whatsnew316-apple-platforms). CPython can now be built for tvOS, watchOS, and visionOS. These platforms are not yet part of the supported platform tiers in PEP 11.
* [Multidimensional `memoryview` slicing](https://docs.python.org/3.16/whatsnew/3.16.html#other-language-changes). You can now slice a multidimensional `memoryview` without copying the underlying data. Writable views also support slice assignment.

See [What’s new in Python 3.16](https://docs.python.org/3.16/whatsnew/3.16.html) for changes across the series.

(Hey, **fellow core team member,** if there’s a feature you’d like highlighted in a future announcement, [email me](mailto:savannah@python.org).)

If you maintain a library or application, try running your tests with this alpha and report any regressions on the [CPython issue tracker](https://github.com/python/cpython/issues).

The next alpha, Python 3.16.0a4, is scheduled for January 12, 2027. The full schedule is in [PEP 826](https://peps.python.org/pep-0826/).

## An update on Windows releases

Steve Dower has stepped down as the Windows release manager. Thank you, Steve, for all the work you’ve put into getting Python into users’ hands over the years.

If you’re a core team member interested in taking on the role, please [reach out](mailto:savannah@python.org).

Windows on Arm remains a [Tier 2 platform](https://peps.python.org/pep-0011/#tier-2), with Diego Russo and Chris Eibl continuing as platform contacts.

## More resources

* [Python 3.16 documentation](https://docs.python.org/3.16/)
* [Changelog](https://docs.python.org/3.16/whatsnew/changelog.html)
* [Support Python through the Python Software Foundation](https://www.python.org/psf/donations/)

## And now for something completely different

The Python 3.16 Film Festival is about the care people put into their work and what they can make together.

Next up is [*Stop Making Sense* (1984)](https://en.wikipedia.org/wiki/Stop_Making_Sense), Jonathan Demme’s concert film of Talking Heads’ 1983 run at the Pantages Theatre in Hollywood. David Byrne starts on stage alone with a guitar. The other band members join one by one as the stage crew wheels equipment into place in full view.

The crew makes the set changes feel like choreography. Each musician changes the sound of the group, and you can hear the others play off what they bring. By the time the whole band is playing, it’s electric.

## Enjoy the new release

Thanks to everyone who contributed to this alpha and to everyone helping us test Python 3.16. If you’d like to support this work, consider volunteering or supporting the [Python Software Foundation](https://www.python.org/psf-landing/).

Happy testing!

Regards from a surprisingly sunny Seattle,

Your release team,\
Savannah Ostrowski\
Ned Deily\
Julien Palard
