---
title: Modernising speed.python.org
publishDate: 2026-12-27
author: Stan Ulbrych
description: >-
  What happened to the benchmark results on the Python Speed Center homepage?
tags: []
published: true
---
CPython has changed quite a bit since 2011. Until recently, you couldn't
really say the same for [speed.python.org](https://speed.python.org/).

Every night we build CPython, run the [pyperformance](https://github.com/python/pyperformance)
benchmark suite on various machines and publish the results on the Python Speed
Center. Here's what you'd have seen if you'd visited the homepage last year.

<figure>

![The old homepage with links to Changes, Timeline and Comparison, followed immediately by the footer.](homepage-before.png)

<figcaption>The homepage in <a href="https://web.archive.org/web/20250118223539/https://speed.python.org/">January 2025</a>.</figcaption>
</figure>

You may have noticed a lack of actual benchmark results. ;-)

The code to display the latest results was there all along! The tables
had [gone missing in 2024](https://github.com/python/codespeed/issues/47)
because a Django template block had been renamed and our homepage was
still using the old name. The entire fix was one line.

I also wanted to be able to tell at a glance
whether CPython was getting any faster, so I added a graph of the last
30 days' results.

<figure>

![The new homepage showing 30 days of benchmark results for speed-python and ampere-one, with the latest runs listed below.](homepage-after.png)

<figcaption>The homepage on 27 December 2026.</figcaption>
</figure>

Each line shows the geometric mean of the benchmark times on one machine,
relative to its first run in those 30 days (lower is better). You can
click on any point to see the individual results. That little dip in the
blue line on Christmas Eve, for example, represents [112 benchmarks](https://speed.python.org/changes/?rev=e67114d12f1301e507ca75b86ab199cafaa92c41&exe=12&env=1).

Incidentally, the [machine responsible for the blue line](https://speed.python.org/about/#machine-x86)
was donated to the PSF by HP back in 2011, almost 15 years ago.

We also fixed a rather serious security issue. Until December, *anyone*
could upload benchmark results to speed.python.org. Absolutely no
authentication required! You could have made CPython look twice as
fast without changing a single line of code. We've since restricted uploads
to close this gaping gap, that somehow went unnoticed for many years.

There's still plenty to do. I'd like to improve the site on mobile and
possibly bring the results from [memory.python.org](https://memory.python.org/)
into the same dashboard.

Many thanks to Matti Picus, Zach Ware, Marie Nordin, and Diego Russo for their
help and support. I'm also grateful to the
[Sovereign Tech Agency](https://www.sovereign.tech/) for supporting me through
their fellowship, which gives me the time to work on projects like this.

[Take a look around](https://speed.python.org/), and if you spot a bug or have
a feature idea, please [open an issue in the Codespeed repository](https://github.com/python/codespeed/issues).
I'd love to hear what would make the site more useful to you.
