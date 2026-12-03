Driver requirements for this fork
=================================

This fork targets Nefarius.ViGEm.Client 1.21.223, which requires a
ViGEmBus driver of the 1.21 generation or newer.

- Minimum: ViGEmBus 1.21.442
- Recommended: ViGEmBus 1.22.0 or newer
  (latest releases: https://github.com/nefarius/ViGEmBus/releases)

The ViGEmBusSetup MSIs that used to ship in this folder were for the
1.16/1.17 driver generation and are NO LONGER COMPATIBLE with this
build, so they have been removed. Install the driver from the official
release page above (the download is a single installer that covers
x64 / x86 / arm64).

HidHide
-------
This fork integrates the HidHide driver to hide the physical controller
while BetterJoy runs, so applications only see the virtual controller.
Any recent HidHide install works (driver 1.4.x, configuration client
1.5.x were verified). Get it from:
https://github.com/nefarius/HidHide/releases

HidGuardian
-----------
HIDGuardian is deprecated and is NOT used by this fork. The HIDGuardian
folder is kept only for legacy setups that were already using it; new
installations should use HidHide instead.
