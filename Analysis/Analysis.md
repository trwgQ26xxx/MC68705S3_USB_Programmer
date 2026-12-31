# MCU Vpp and reset control circuit (see Original_schematic.png)

Supply rail: +26 V. Output: MCU pin 23 (RESET/Vpp). Control: PB0 (pin 11).
Q4 has no external control signal: R9 and C4 go to ground only.

## Components

| Component | Function |
|---|---|
| Q2 (TIP41C) + R5 (22 ohm) | Emitter follower; emitter = pin 23, Vpp ~ V(base Q2) - 0.7 V |
| R3 (4 k) | Feeds the base of Q2 and the zener stack from 26 V |
| VR2 (4.7 V) + VR4 (18 V) | Set the base of Q2 to 22.7 V |
| Q1 (2N3904) + CR1 (1N914) | Shorts VR4; base driven by PB0 / R4 |
| R4 (22 k) | Pulls the base of Q1 to +26 V (Q1 on when PB0 is an input) |
| CR1 | Raises Q1 threshold (~1.3 V) for noise margin; limits PB0 to ~1.4 V |
| CR2 (1N914) | Base of Q2 -> node C; pulls the base of Q2 down when Q3 conducts |
| CR3 (MBD201, Schottky) | Pin 23 -> node C; pulls pin 23 to ~0.3-0.5 V when Q3 conducts |
| C3 (0.47 uF) | At node C; softens the Vpp rise after reset |
| Q3 (2N3904) | Collector at node C, emitter to ground; resets the MCU |
| Q4 (2N3906) | PNP, emitter on 26 V; drives the base of Q3 through R8 (22 k) |
| R6 (10 k) | Pulls the base of Q4 to the rail |
| R9 (1 k) + C4 (0.1 uF) | Differentiator at the base of Q4; detects the rising edge of 26 V |
| CR4 (1N914) | Discharges C4 into the rail when 26 V drops out |

## Vpp control via PB0

| PB0 | Q1 | Base of Q2 | Vpp (pin 23) |
|---|---|---|---|
| Output, low | off | 4.7 + 18 = 22.7 V | ~21-22 V (programming) |
| Input (after reset) | on (~1 mA from R4) | ~5.5 V | ~4.5-5 V (normal operation) |

- After reset PB0 is an input, so Vpp ~ 5 V (safe default).
- Q1 base + CR1 clamp PB0 to ~1.4 V, so the 26 V from R4 never reaches the MCU.
  Port B is a current-limited source (~1 mA), so driving PB0 high is allowed.
  The original code does this (PORTB = $F5, then DDRB = $FF).

## Reset pulse at 26 V switch-on

1. The rail rises, C4 is empty, and its charging current turns on Q4.
2. Q4 drives Q3 through R8.
3. Q3 pulls node C low; through CR3, pin 23 drops to ~0.3-0.5 V (reset, active low).
4. CR2 pulls the base of Q2 to ~0.8 V, so Q2 is off and does not fight Q3.
5. C4 charges through R9 (tau = 0.1 ms); R6 pulls the base of Q4 up, and Q4 and Q3 turn off.
6. C3 charges through Q2 and CR3, so Vpp rises gently to the level selected by PB0 (~5 V or ~22 V).

Notes:
- The rail must rise at >= ~0.2 V/ms (base current of Q4 = C4*dV/dt).
- CR4 empties C4 when 26 V drops out, so the pulse repeats on every switch-on.
- The pulse occurs only at switch-on, not at switch-off. To reset, cycle the 26 V supply.
- Q2 only sources current. The Vpp fall from ~22 V to ~5 V depends on the load on pin 23 and on C3 discharging.

## Modification: external reset

Q3 can force reset at any time while 26 V is present, so the rest of the circuit stays unchanged.

- Remove Q4, R8, R6, R9, C4 and CR4.
- Arduino pin -> ~4.7 k -> base of Q3.
- 10-47 k from the base of Q3 to ground keeps Q3 off while the pin is high-impedance (start-up, upload).
- Common ground.

Logic: pin HIGH = reset (pin 23 ~ 0.3-0.5 V, Q2 off via CR2); pin LOW or input = no reset, Vpp set by PB0.

Currents: base current = (5 - 0.7) / 4.7 k = 0.9 mA; Q3 sinks only ~6 mA (from R3 through CR2), so even 10 k works.
The base of Q3 is clamped to ~0.7 V, so the Arduino never sees high voltage.

## PROG and VERF LEDs

Both are active low (PB1, PB2).

| Stage | PROG (PB1) | VERF (PB2) |
|---|---|---|
| Power-on, before code runs | off (inputs) | off |
| Start of programming | on | off |
| Programming | blinking (toggles on every byte) | off |
| Verification | steady on | off |
| Verification OK | on | on |
| Verification error | on | off |

- At the end the MCU loops forever and the LEDs keep their last state.
- Zero bytes are skipped without delay (fast flicker); non-zero bytes blink slowly (~30 ms programming delay).
- Both permanently off: the code never set PORTB (no 12 V on PC0, so no bootstrap entry), or it hung in backdoor mode with protection enabled.
