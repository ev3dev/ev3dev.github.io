---
author: "@dlech"
title: "ev3dev-trixie beta 1"
excerpt: >-
  <img src="/images/news/ev3dev-trixie-awake-small.png" alt="An EV3, just out of the ice, says: I'm awake! Did I miss any updates?" style="width: 300px; max-width: 100%;" class="image-responsive pull-right" />
  <p>ev3dev has been frozen on Debian 9 for a long time. Now it has caught up:
  <strong>ev3dev-trixie beta 1</strong> is based on Debian 13.</p>
---

<img src="/images/news/ev3dev-trixie-awake.png" alt="Five pictures in the style of the EV3 screen. An EV3 sleeps inside an iceberg, and its light comes back on. The ice breaks: Crack! The EV3 asks: I'm awake! Did I miss any updates? The screen answers: Yes. 4 Debian releases. Buster, bullseye, bookworm, trixie. Updating... Then the EV3 stands on land and asks two penguins: Do you think people will like me better with new software? A penguin answers: They never stopped." style="max-width: 100%;" class="image-responsive" />

ev3dev has been frozen on Debian 9 for a long time. Now it has caught up:
**ev3dev-trixie beta 1** is based on Debian 13.

It comes with Python 3.13, MicroPython 1.25, Pybricks MicroPython 2.0 and Linux kernel
6.18. Some highlights: The EV3 starts faster, programs start sooner, and there is a
progress bar during startup instead of tiny log text.

This is a beta for the LEGO MINDSTORMS EV3 only. There is no upgrade from older versions, so
use a second SD card if you want to keep your old system.

- [Download it and read what is new][1]
- [Tell us how it works for you][2]. The known issues are there, too, and many ideas for
  what to do next.

If you need something proven, [ev3dev-stretch R4][3] is still the stable version.

This release is dedicated to @GrowFlavor, who really got this ball rolling again. He tested
newer versions of Debian and Python on the EV3, answered many questions, and encouraged
others to share their projects. Thank you. You will be missed.

[1]: https://github.com/ev3dev/ev3dev/releases/tag/ev3dev-trixie-2026-12-29
[2]: https://github.com/orgs/ev3dev/discussions/1688
[3]: /downloads
