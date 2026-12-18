# Newbroo Diagnostic Cart

**A test cartridge for the Atari 2600 (NTSC). Manual.**

The cart tests a 2600's chips, switches and controller ports, and shows each result by
name, on the screen. It is written to keep running on a broken console: it keeps
nothing in RAM, uses no stack, and never waits on the 6532's timer, so a bad 6532 can't
stop its screen from coming up.

It has two screens. Screen 1 holds the tests. Screen 2 shows the 16 hues, for the
console's color and the video circuit after it.

## Quick start

1. With the console off, insert the cart. Turn the console on. Screen 1 appears.
2. Read the DATA rows first (the staircase at the top).
3. Flip each console switch, push each joystick direction and press each fire button.
   Its cells go dark while it is held.
4. Press the left joystick's fire button for screen 2, the hues. Press it again for
   screen 1. Holding it changes nothing more; one press, one change.
5. Game Reset starts the RAM test again.

## Screen 1: the tests

![Screen 1 on a healthy console](images/screen1.png)

*Screen 1 on a healthy console: Color, both difficulty switches at B (cells 6 and 7 of
the SW row are dark at B), nothing held.*

### How to read a row

Every row has 8 cells, one for each bit, numbered 0 to 7 from the left. **A lit cell is
good. A dark cell is a bit that failed,** or, in the rows for switches and controls, a
switch or direction that is active.

Cell 0 is on the left in every row, so a fault on one data line darkens the same column
everywhere. One result of this: the left joystick's cells are 4 to 7, on the right side
of the JOY and FIRE rows.

Every row is drawn by the TIA (the graphics chip). A TIA data fault shows in every row,
the 6532's included, which is why the DATA rows come first.

### DATA: the TIA's data inputs (rows FF and D0 to D7)

A full bar (FF), then a staircase: row D0 lights only cell 0, row D1 only cell 1, and
so on to D7. Each row is drawn through its own data line alone.

- **A step missing** (row Dk empty, and cell k missing in every row): the TIA's data
  input Dk is stuck low, or its connection to the data bus is open.
- **A stripe down every row** at cell k: Dk is stuck high. Colors change too, since
  every color is written through the same lines.
- **D1 is the exception.** The TIA's vertical sync is switched through D1, so D1 stuck
  either way gives a rolling picture instead of a screen.

### GREYS: brightness (bands L0 to L7)

Eight bands, black at the top to white at the bottom, each brighter than the one
above. **Two bands that look the same** name a dead brightness line, LUM0, LUM1 or LUM2,
in the TIA's outputs or the video circuit after them (when the DATA rows are whole):

| Dead line | Bands that look alike |
|---|---|
| LUM0 | L0 and L1, L2 and L3, L4 and L5, L6 and L7 |
| LUM1 | L0 and L2, L1 and L3, L4 and L6, L5 and L7 |
| LUM2 | L0 and L4, L1 and L5, L2 and L6, L3 and L7 |

### RAM: the 6532's memory

All 128 bytes are written every frame, each with a different value, and read back the
next frame. **A dark cell is a data bit that came back wrong** in some byte. The row
remembers a failure until Game Reset, so a fault that comes and goes still shows. If
the row breaks up into several dark cells, suspect the 6532's address lines or the chip
itself.

### SW: the console switches

| Cell | Switch | Lit | Dark |
|---|---|---|---|
| 0 | Game Reset | up | pressed |
| 1 | Game Select | up | pressed |
| 2 | (none) | normally | |
| 3 | Color / B-W | Color | B-W |
| 4, 5 | (none) | normally | |
| 6 | Left difficulty | A | B |
| 7 | Right difficulty | A | B |

A cell that doesn't follow its switch: the switch, its wiring, or the 6532's port B.

### JOY: the joysticks

Cells 0 to 3: the right joystick's up, down, left and right. Cells 4 to 7: the left
joystick's up, down, left and right. **A cell goes dark while its direction is held.**
A cell dark with nothing held: a stuck switch in the joystick (try another), the port,
or the 6532's port A.

### TIM: the 6532's timer

Three tests every frame: the timer is set at three of its speeds (a count every 8, 64
and 1024 cycles) and read back a fixed time later. **A dark cell is a bit of the timer
that read wrong** in at least one test, and points at the 6532. Games use this timer to
pace their frames, so a bad one can make games hang or roll while this cart's screen
stays up.

### FIRE: the fire buttons

The left joystick's button lights cells 4 to 7, the right one's cells 0 to 3, each
under its joystick's cells in the JOY row. **A half goes dark while its button is
held.** Dark with nothing pressed: the button, the cable, the port, or the TIA's input
(the fire buttons come through the TIA, not the 6532).

### A4 and A5: the TIA's address lines

Both rows are lit on a healthy console. **A row goes dark while that TIA address input
is stuck low.**

- With A4 stuck low, every label on the screen is gone too: the cart can't reach what
  draws them. The A4 row is then the second row from the bottom. A real console may
  also show one or two narrow stripes at random places: the two objects the labels use,
  left as they powered up.
- The TIA's other address faults can't be shown by any screen. A0, A2 or A3 stuck low
  give a black screen. A1 stuck low, or any address line stuck high, gives a rolling
  picture.

## Screen 2: the hues

![Screen 2, the hues](images/screen2.png)

*Screen 2: hue 0 (grey) at the top to hue 15, each at middle brightness, labelled H0 to
H15 on the right.*

Press the left fire button to get here, and again to go back.

- **All grey:** no color. The TIA's color output, the color circuit after it, a video
  mod or TV that drops color, or a TV set to black and white. (The console's B-W switch
  doesn't affect this screen.)
- **Hues wrong or shifted:** the color adjustment. Consoles with a color trimmer on the
  board can be set with this screen. Guides differ on the target; the one most often
  given is that H1 and H15 look alike. Let the console warm up first, and turn the
  trimmer in very small steps.

## When the screen doesn't come up

- **A black screen:** the console's power or clock, the 6507 CPU, the cart's
  connection, or the TIA (some of its address lines stuck low give a black screen).
- **A rolling picture:** the TIA's data line D1, its address line A1 stuck low, or any
  of its address lines stuck high; or the TV or video mod.
- **A dead 6532 alone doesn't stop the cart.** A picture whose RAM, TIM, SW or JOY rows
  are broken points at the 6532 even when no game will run.

## What faults look like

These pictures come from a model of the 2600 with each fault planted. A real console
can differ in the details.

| | |
|---|---|
| ![D3 stuck low](images/d3_low.png)<br>**TIA D3 stuck low:** row D3 empty, cell 3 dark everywhere. | ![D5 stuck high](images/d5_high.png)<br>**TIA D5 stuck high:** a stripe at cell 5 down every row, colors changed. |
| ![LUM1 dead](images/lum1_dead.png)<br>**LUM1 dead:** L2 looks like L0, L3 like L1, L6 like L4, L7 like L5. | ![RAM bit 5 stuck low](images/ram5_low.png)<br>**6532 RAM bit 5 stuck low:** RAM cell 5 dark. |
| ![Switches and controls held](images/held.png)<br>**Held:** Reset and Select pressed, B-W, difficulties at A; left stick up, right stick right; the left fire button. | ![Timer bit 2 stuck high](images/tim2_high.png)<br>**6532 timer bit 2 stuck high:** TIM cell 2 dark. |
| ![Timer stopped](images/tim_stopped.png)<br>**6532 timer stopped:** the TIM row broken. | ![TIA A4 stuck low](images/a4_low.png)<br>**TIA A4 stuck low:** the A4 row dark, every label gone. |
| ![TIA A5 stuck low](images/a5_low.png)<br>**TIA A5 stuck low:** the A5 row dark. | ![No color](images/no_color.png)<br>**No color (screen 2):** every band the same grey. |

## Notes

- **NTSC only:** 262 lines a frame, 60 frames a second.
- The RAM and timer tests use an instruction outside the 6502's documented set, which
  every original 2600 runs. Some clone consoles (the Flashback 2) don't: there the RAM
  and TIM rows will be wrong.
- Atari is a trademark of its owner. This cart is not made or endorsed by Atari.

Copyright 2026 Newbroo Games.
