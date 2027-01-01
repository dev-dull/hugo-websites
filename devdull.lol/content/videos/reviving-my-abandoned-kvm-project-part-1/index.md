---
title: "Reviving My Abandoned KVM Project (Part 1)"
date: 2027-01-01T16:43:22+00:00
draft: false
showHeadingAnchors: true
showReadingTime: false
showDate: false
---

{{< youtube _4jnpxI-95o >}}

## Description
Ever wonder why I had a Raspberry Pi and an HDMI-to-CSI bridge lying around for the AI-plays-SNES streams? In 2019 I was building my own remote management box for PCs, and then PiKVM launched, way more complete than anything I'd built. Now a bunch of companies (even Ubiquiti) are making these, so I'm dusting mine off.

Part 1 goal: get back to where I was in 2019. Press the power and reset buttons from a Pi, read the power and drive LEDs, and pull a frame of the BIOS over HDMI. How hard could it be? Stick around for the body count.

Homelab, episode 0x00E:
0:00 Where the SNES stream parts came from
0:43 The project PiKVM beat me to
1:53 The goal: back to 2019
2:30 Donor motherboard and the header for the header
3:02 Three circuits, one theme
5:20 Bonus: the PC speaker
5:35 Hooking it all up
5:56 Moment of truth
7:17 Post-mortem
8:40 A comedy of errors
9:49 Pressing the power button from Linux
10:55 The bridge in the wrong port
11:37 Grabbing a frame of the BIOS
14:37 Success, and what's next

What's in the box:
- My project (it's had a few names): https://github.com/dev-dull/PiPMI
- PiKVM, the project that beat me to it: https://pikvm.org
- The AI-plays-SNES videos where this hardware first showed up: [link]
- HDMI-to-CSI bridge adapter (TC358743 chip)
- Raspberry Pi, transistors, a breadboard, and a 4790K donor board

PiPMI, IPMPi, or something better? Help me name it in the comments.

If you like watching me fry hardware so you don't have to, subscribe.

❤️ Patreon: https://www.patreon.com/cw/Questionable_Commands

#homelab #raspberrypi #kvm #pikvm #diy
