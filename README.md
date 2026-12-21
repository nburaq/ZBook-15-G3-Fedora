ZBook 15 G3 Fedora Fixes

I ported the install scripts to Fedora 45 based on https://github.com/Ahmad-b1995/hp-zbook-linux and tested them on a ZBook 15 G3 (kernel 7.3.7 to 7.3.9, KDE Plasma on Wayland). Parts of the port were written with Claude's help, and I tested each step on the laptop. I have a patch that applies cleanly to current main, and I can open a pull request if you want it.

What works on the 15 G3:
- Wi-Fi/airplane-mode LED turns amber in airplane mode.
- Speaker-mute and mic-mute LEDs follow mute.
- The touchpad on/off button works, and its LED follows it.

Thanks to Ahmad-b1995 for his hard work.
