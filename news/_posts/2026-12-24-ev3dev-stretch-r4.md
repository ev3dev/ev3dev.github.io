---
author: "@dlech"
title: "ev3dev-stretch R4 Release"
---

<img src="/images/news/brickman-stable-stamped.png" alt="Stamped with text: Stable" style="width: 300px; max-width: 100%;" class="image-responsive pull-right" />

More than six years after the last release, people are still using ev3dev-stretch!
Some things have stopped working since then because of changes outside of ev3dev. So
here is ev3dev-stretch R4, a very minor release for the LEGO MINDSTORMS EV3 that fixes
them.

The new SD card image can be found on the main [downloads page][1].

[1]: /downloads

<!--more-->

Changes since ev3dev-stretch R3:

- `apt update` and `apt install` work again. Debian moved stretch to an archive
  server, so older images can no longer install packages without changes.
- Updated to Debian 9.13, with the last security updates for stretch
- Updated `pybricks-micropython` to 2.0.0
- Fixed the validation error when flashing with newer versions of Etcher
  [balena-io/etcher#4079](https://github.com/balena-io/etcher/issues/4079). You can
  flash the `.img.xz` file directly, without extracting it first.
- Each EV3 now creates its own machine ID on the first boot

You do not have to flash your SD card again to fix `apt`. [Getting started][2] explains
how to do it on an older image.

This release is only for the EV3. For Raspberry Pi and BeagleBone, use
[ev3dev-stretch R3][3]. Debian no longer supports stretch, so there will be no new
security updates.

[2]: /docs/getting-started/#step-61-optional-fix-apt-on-older-ev3-images
[3]: https://github.com/ev3dev/ev3dev/releases/tag/ev3dev-stretch-2020-04-10
