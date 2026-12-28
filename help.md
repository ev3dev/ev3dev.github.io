---
title: "Help with startup problems"
permalink: /help/
excerpt: "What to do if your EV3 does not start or shows a startup problem."
---

* Table of Contents
{:toc}

This page is for the LEGO MINDSTORMS EV3 with ev3dev-trixie.

A normal startup looks like this:

1. The red lights are on and the screen shows the MINDSTORMS logo and "Starting...".
2. After a few seconds, a progress bar appears.

   {% include /util/screenshot.html source="/images/startup/progress-bar.png" caption="Progress bar during the startup" %}

3. In less than a minute, you see the menu of Brickman and the lights turn green.

The first startup of a new SD card can take a few minutes, because ev3dev has to set some
things up.

If something does not work, first try these things:

* Charge the battery or use new ones.
* Unplug everything from the EV3: motors, sensors and USB devices.
* Restart the EV3: press the *back* and *center* buttons at the same time. This works even
  if nothing else does. If the menu still works, use *Reboot* there instead, because a
  reset can damage files.

## The screen shows "Startup problem"

{% include /util/screenshot.html source="/images/startup/startup-problem.png" caption="Example of a startup problem" %}

The text below the title says what is wrong. If there is a second line, it is the last
error from Linux. It helps us to find the problem, so please include it if you ask for
help.

### Linux can't find the SD card.
{: .screen-message}

* Take the SD card out, put it back in and make sure that it clicks into place. Then
  press the *back* and *center* buttons at the same time to restart the EV3.
* Try another SD card. Cards larger than 32GB do not work with the EV3.

### Partition 2 is missing on the SD card.
{: .screen-message}

The image was not written completely. [Write it to the SD card again][write].

### Can't open the files on the SD card.
{: .screen-message}

The files are damaged. This can happen if the battery was empty or the EV3 was reset while
it was running.

* If there is nothing important on the card, [write the image to the SD card
  again][write].
* If you have a computer with Linux, you can try to repair the card. Look up its name
  with `lsblk`, then run `sudo fsck.ext4 -f /dev/...` for the partition with the name
  `EV3DEV_ROOTFS`.
* If it happens again, try another SD card.

### Can't start systemd.
{: .screen-message}

Files are missing or damaged. Do the same as for "Can't open the files on the SD card."

### The startup is taking too long.
{: .screen-message}

Linux is running, but the menu did not appear in twice the usual time.

* Wait a few minutes. A startup can take longer after an update. The message goes away
  when the menu is ready.
* Try to connect [with SSH][ssh]. If it works, `systemctl --failed` shows programs that
  did not start and `journalctl -b` shows all messages.
* If you can't connect, look at the [messages of the startup](#show-the-messages-of-the-startup).

## The screen shows something else

### The progress bar stops

If the bar does not move for more than a minute and there is no message, Linux has
stopped. Press the *back* and *center* buttons at the same time to restart the EV3. If it
happens each time, look at the [messages of the startup](#show-the-messages-of-the-startup).

### The MINDSTORMS logo stays on the screen

The EV3 did not find ev3dev on the SD card, or can't read it. If the EV3 starts the
normal LEGO software although the SD card is in, it is the same problem.

To see if the EV3 or the SD card is the cause, take the SD card out and restart the EV3.

If the LEGO software starts, the EV3 is fine:

* Put the SD card back in and make sure that it clicks into place. Restart the EV3.
* [Write the image to the SD card again][write].
* Try another SD card. Cards larger than 32GB do not work with the EV3.

If nothing starts, with or without the SD card, the firmware in the internal memory of the
EV3 could be damaged. This is very unlikely, unless someone has experimented with it.

Only in this case, update the firmware with the LEGO software on your computer. If it does not
find the EV3, hold down the *back*, *center* and *right* buttons, release *back* when the
EV3 restarts and release the others when the screen says "Updating...".

## Show the messages of the startup

You can turn off the progress bar and see the messages of Linux instead:

1. Turn off the EV3 and put the SD card into your computer.
2. Open the drive with the name `EV3DEV_BOOT`.
3. Open the file `uEnv.txt` with a text editor and add this line at the end:

       boot_progress=no

4. Save the file, eject the SD card and put it back into the EV3.

If the startup stops, take a photo of the last messages on the screen. To get the progress
bar back, remove the line.

## Ask for help

If nothing here helps, [tell us about it](/support). Please include a photo of the screen
and say what you did before the problem started.

[write]: /docs/getting-started/#step-2-flash-the-sd-card
[ssh]: /docs/tutorials/connecting-to-ev3dev-with-ssh/

<style>
  h2 { margin-top: 70px; }
  h3 { font-size: 20px; font-weight: bold; margin-top: 45px; margin-bottom: 15px; }
  h3.screen-message { background: rgb(172, 180, 119); color: black; font-family: monospace; font-weight: normal; max-width: 356px; padding: 8px 10px; }
  li { margin-bottom: 8px; }
</style>
