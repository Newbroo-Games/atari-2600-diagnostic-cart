# Newbroo Diagnostic Cart

A diagnostic cartridge for the Atari 2600 (NTSC). It tests the console's chips,
switches and controller ports, and shows each result by name, on the screen. It keeps
running on a broken console: it holds nothing in RAM and never waits on the 6532's
timer, so a bad 6532 can't stop its screen from coming up.

- **ROM:** [diag-cart.bin](diag-cart.bin), 4K, no bank switching.
- **Manual:** [read it here](docs/manual.md), or download the
  [PDF](docs/diag-cart-manual.pdf).

![Screen 1 on a healthy console](docs/images/screen1.png)

## Running it

Put the ROM on a 4K cartridge (an EPROM board or a flash cart), or open it in an
emulator such as Stella. Plug a joystick into the left port: its fire button switches
between the test screen and the hue screen.

NTSC consoles only. Some clone consoles (the Flashback 2) don't run its RAM and timer
tests right.

Copyright 2026 Newbroo Games. Atari is a trademark of its owner; this cart is not made
or endorsed by Atari.
