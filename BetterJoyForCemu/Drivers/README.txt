Driver requirements for this fork
=================================

This fork targets Nefarius.ViGEm.Client 1.21.223, which requires a
ViGEmBus driver of the 1.21 generation or newer.

- Required / validated: ViGEmBus **1.21.442** — the exact driver version
  the author uses and validated against this build (client 1.21.223 +
  driver 1.21.442 sustained ~170k raw HID reports at 200 Hz with zero
  issues, and both XInput and DS4 virtual outputs were verified live).
- The official installer covers x64 / x86 / arm64 in a single download:
  https://github.com/nefarius/ViGEmBus/releases

The ViGEmBusSetup MSIs that used to ship in this folder were for the
1.16/1.17 driver generation and are NO LONGER COMPATIBLE with this
build, so they have been removed.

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
