# epccs

Hi, I am Ron. I am an electrical engineer who likes a mix of power electronics and microcontrollers. I am in the process of switching gears back to my microcontroller projects; I was not able to do much of that at my last job, but now that I have admin rights on the computer in front of me again... I can make progress. Three and a half years ago I was starting to get the hang of VSCode with IntelliSense for AVR microcontrollers and thought that was amazing, but looking at how AI can get projects started now... it is just nuts, I can't believe how much has changed in such a short time.

## Musings (bimonthly)

I think out loud here every couple months. Older ones move to [musings.md](musings.md).

### One control wire, a bank of loads, and sync drift

This round I've been thinking about a wiring pattern that shows up more than you'd expect: a group of electrical loads, each with its own little MCU, all sharing power (ground included) and a single control line. Pulse or toggle the control line and every load steps to its next mode. Some lighting systems do exactly this to step a string of fixtures through scenes, but I want to keep it generic: think of any bank of loads that can be toggled through several modes, like off → low → high → pulse → back to off.

It looks great on the bench. Three units on a short harness, you toggle the line, and they all step together. The trouble is that it's open loop. Every load keeps its own copy of "what mode are we in" and nobody ever checks that the copies still agree. That's where sync drift comes in.

Each MCU has slightly different internal timing. An internal RC oscillator can be off by a few percent from part to part, and it moves with temperature and supply voltage. That's not much until the firmware uses time to make decisions: debounce windows, "a pulse shorter than X is a toggle, longer than Y is something else," or timed sequences inside a mode. The same edge on the shared wire turns into a spread of event times across the loads, and the spread gets wider the longer a load runs on its own clock between edges. A 3% difference across a 2 second window is 60 ms, which is plenty to land one unit on the other side of a timing threshold.

Then add the real-world stuff:

- **RC clock drift**: units that sit at the edge of a timing window classify the same pulse differently.
- **Contact bounce**: if a mechanical switch drives the line directly, one unit's debounce sees one clean edge and another unit sees two.
- **Supply drop across wire runs**: the shared ground isn't really one ground. The far end of a long run sits at a slightly different potential when the loads are drawing current, so the control line crosses the input threshold at a different moment (or not at all) out there. It's worse right when the loads switch modes and the current changes, which is exactly when you're sending the next pulse.

Over dozens of mode toggles, eventually one load registers a double edge or misses a pulse. It's now one step out of phase with the rest of the array, and since every later command is relative ("go to the *next* mode"), it stays wrong forever. The error never heals, it only stacks up. The usual fix in the field is to power-cycle the whole bank, which tells you the design had no way to get back in sync.

#### Ways to keep a bank of loads from drifting apart

I've been chewing on options, roughly from cheapest to most involved. The first group keeps the single wire and the toggle idea:

1. **Clean up the edge at the source.** Don't let a mechanical switch drive the line directly. Debounce it once, in one place (a controller MCU or at least an RC + Schmitt trigger), and drive the line with a transistor that gives a fast, clean edge. Each load then sees one edge per command instead of each one running its own debounce on raw contact chatter.

2. **Give the inputs margin against ground offset.** Use Schmitt trigger inputs with hysteresis, and signal at a level well above the expected ground shift (e.g., switch the control line near the supply rail rather than at logic level over a long run). An optocoupler or current-loop input at each load takes the ground offset out of the picture.

3. **Let the edges be the clock.** Don't make decisions that depend on long free-running time intervals in each MCU. Restart any timing on every edge the control line sends, so the local oscillator only has to be accurate over a short interval. If the timing really matters, a ceramic resonator or crystal instead of the internal RC shrinks the spread a lot for not much money.

4. **Send absolute commands instead of relative toggles.** This is the big one. "Go to the next mode" accumulates error; "go to mode 3" doesn't. On one wire, that could be a pulse count (three pulses in a burst means mode 3) or a pulse width that encodes the mode number. A unit that missed the last command is right again as soon as it hears the next one.

5. **Add a reset gesture.** Even if you stay with toggles, define something unmistakable, like holding the line low for a couple of seconds, that drives every load to a known home mode. It's cheap insurance and it gives the user (or the controller) a way to recover without cutting power.

6. **Re-broadcast the full state periodically.** Even a slow refresh of "everyone, you're in mode 3" on the single wire makes the system self-healing, since a unit that slipped gets corrected on the next pass.

7. **Close the loop.** Make the control line open-drain/wired-OR so a load can hold it low until it has finished its transition (nobody proceeds until everyone is ready), or add a status line back to the controller.

The second group gives up on toggling and changes what the wire carries:

8. **Discrete analog/PWM channels (zero local state).** Instead of sending *events* that each load has to count, put the *state itself* on the wire, continuously. A few options:
   - **Analog level**: the control voltage maps to a mode through threshold bands (like the 0–10 V dimming interface used in lighting). The load just reads the level and goes there. There's no count to lose, so there's nothing to drift. The catch is that ground offset shifts the level directly, so you only get a handful of modes with wide bands between them.
   - **PWM duty cycle**: the load measures high time over period and maps the duty to a mode. Both measurements come from the same local clock, so a few percent of RC error cancels out in the ratio. And since it's edges rather than a level, it shrugs off ground offset much better than analog.
   - **Discrete lines**: one wire per bit, so N wires give 2^N modes, and each load reads them directly like DIP switches. More copper, zero ambiguity.

   In all three, a load that browns out, reboots, or misses something just reads the wire again and lands in the right mode. That's the property I'm really after.

9. **Serial buses.** At some point the honest answer is a real bus with addressing, framing, and error checking:
   - **CAN bus**: differential, with arbitration and CRC built into the hardware, and every node acknowledges every frame, so the loop is closed for free. It wants a decent clock (crystal or resonator) on each node, and the MCU needs a CAN peripheral plus a transceiver.
   - **LIN bus**: strictly speaking a single-wire bus, not differential, but it belongs here because it was designed for exactly this problem in cars. Every frame starts with a break and a sync field, and the slaves use that to measure and correct their bit timing, so cheap nodes running on internal RC oscillators stay in step. One master polls, so nothing talks out of turn.
   - **RS-485 / DMX512**: RS-485 is the differential physical layer, good for long runs and tolerant of ground offset. DMX512 runs on top of it and is basically option 6 taken all the way: the controller resends the full state of every channel many times a second, so receivers don't need memory to stay in sync. Lighting landed on this for a reason.

My gut says options 1, 4, and 5 together get you most of the way while keeping the one-wire simplicity that made the idea appealing in the first place. If you can spare a wire or two, PWM or discrete lines (option 8) remove the drift problem entirely rather than managing it. Option 9 is where it stops being a "control wire" and starts being a network, and LIN is the one I keep coming back to because it was built for cheap nodes with sloppy clocks.

So the question for next time: at what point does a one-wire scheme stop being simpler than just putting a proper bus in?

## Thanks for visiting

That is it for now.
