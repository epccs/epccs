# Musings (not yet explored)

Scratch pad for ideas I haven't worked through yet. Nothing here is finished; some of it will turn into a musing on the landing page, and some of it will turn out to be a bad idea. In no particular order.

- **Using the MCU's NVM to hold the open-loop state at startup, and timing power cycles.**
  This follows on from the sync drift musing. A lot of cheap lamps and fixtures don't have a control wire at all: the power switch *is* the control. Flip it off and back on quickly and the light goes to the next mode; leave it off for a while and it comes back in its default mode. To do that, the MCU has to remember its mode across a power loss (EEPROM, or a page of flash) and also work out *how long* it was off, with no power to run a clock while it was off.

  Ways I can think of to measure the off time:
  - **Write a "just booted" flag right away and clear it after a second or two of run time.** If the flag is still set at the next boot, the last on-time was short, so this is a quick toggle. That doesn't measure the off time; it measures the *on* time, which is a different gesture than what the user thinks they're doing.
  - **An RC on a spare pin.** Charge a capacitor while running, and at boot check whether it's still above the input threshold (or read it with the ADC). The decay curve gives a rough off time. Cheap, but it moves with temperature, cap tolerance, and leakage through the pin's protection diodes, and the threshold is a function of VDD, which is still ramping at boot.
  - **Use the bulk capacitance itself.** Watch how fast the supply collapses, or look at whether the holdup cap on the regulator still had charge when the MCU came back. It comes for free, but it depends completely on the load and the power supply in front of the MCU.

  Problems I expect:
  - **Writing NVM while the power is going away.** If the mode gets saved at power-down, the write has to finish before VDD drops below the minimum for programming. EEPROM byte writes take a few ms, flash page erases can take tens of ms and stall the CPU. Without brown-out detection, and enough holdup to finish the write, you get a corrupted byte, and the next boot reads garbage as the mode.
  - **Writing it at power-up instead.** Safer timing, but now every power cycle costs a write. Write endurance (typically ~100k cycles for EEPROM, often 10k for flash) sounds like a lot until someone uses the light switch as a mode selector several times a day for ten years. Wear leveling across a ring of slots helps.
  - **Knowing which copy is valid.** Two copies with a sequence number and a CRC, and always write the one that isn't current, so a torn write leaves the old one intact. Then boot reads both and takes the newest valid one.
  - **A bank of loads on one switch drifts apart again.** Every unit has its own holdup cap, its own RC tolerance, and its own threshold. Toggle the switch right at the edge of the "short" window and some units step to the next mode while others reset to default. Now they're out of phase, and since the gesture is relative ("next mode"), they stay that way. Same disease as the control-wire version, just with the mains switch as the wire.
  - **The user doesn't know the rules.** Someone flicks the switch because the bulb flickered, or a power blip from the utility does it for them, and the light ends up in strobe mode. A brownout that's shorter than the window looks exactly like a deliberate toggle.
  - **Startup glitches.** Before the MCU has read NVM and decided on a mode, what do the outputs do? A brief flash at full power on every boot is easy to ship by accident.

  Open question: is there a timing scheme that makes all the units in a bank agree without any communication, or is a reset-to-default after a long off time the best you can do?

- **When does a one-wire scheme stop being simpler than a proper bus?** The question I left hanging at the end of the sync drift musing. I'd like to try putting real numbers on it: part cost, code size, wire count, and how much debugging time the cheap scheme costs once it's in the field.

- **LIN on a cheap MCU with an internal RC oscillator.** Actually try the break/sync auto-baud on a part without a LIN peripheral and see how far off the RC can be before it stops working.

- **Bringing the old AVR projects forward.** Which of my 8-bit projects are still worth maintaining, and which should just move to an ARM part now that the toolchain story on Linux is so much easier?
