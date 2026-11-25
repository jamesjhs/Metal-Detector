# Metal Detector - Five Veroboard Working Design

This README is the current build reference for a single-coil PLL metal detector split across five independent veroboards joined with edge connectors.

Current architecture:

```text
Board 1: power input, +6V regulator, VREF midpoint, 0V distribution
Board 2: 2N2222 Colpitts oscillator, CD4046B PLL/VCO, loop filter, high-pass zero
Board 3: first amp, second amp, auto-zero integrator, output buffer
Board 4: positive/negative LM3914 bargraph display with mirror amplifier and deadband
Board 5: NE555 audio VCO and speaker/piezo driver
```

The detector is centred around a regulated +6V rail. The analogue midpoint reference is:

```text
VREF = +3.0V nominal
```

Board 2 bench update: the current experimental PLL is running from **9V**, with a measured coil oscillator frequency of **87kHz**. The +6V_REG and VREF_3V wiring elsewhere in this document describes the original five-board design. See the Board 2 bench findings below for the 9V setup; its VCO calibration midpoint is **4.5V**, not 3V. This does not change the downstream amplifier/high-pass reference to 4.5V.

No-target detector signal sits close to VREF. Target events move the signal above or below VREF depending on the direction of the PLL frequency error and the inversion through the amplifier chain.

## Official Datasheet References

Use these manufacturer datasheets as the pinout authority:

| Device | Function in this project | Official source |
|---|---|---|
| L7806 / L78 series | +6V regulator | STMicroelectronics L78 datasheet: https://www.st.com/resource/en/datasheet/l78.pdf |
| CD4046B | PLL, phase comparators, VCO | Texas Instruments CD4046B datasheet: https://www.ti.com/lit/ds/symlink/cd4046b.pdf |
| LM358 / LM358B | Dual single-supply op-amp | Texas Instruments LM358 datasheet: https://www.ti.com/lit/ds/symlink/lm358.pdf |
| LM3914 | Linear LED bargraph driver | Texas Instruments LM3914 datasheet: https://www.ti.com/lit/ds/symlink/lm3914.pdf |
| NE555 / LM555 | Audio astable VCO | Texas Instruments NE555/LM555 datasheet: https://www.ti.com/lit/ds/symlink/ne555.pdf |
| P2N2222A / 2N2222A family | NPN oscillator and speaker driver transistor | onsemi product page: https://www.onsemi.com/products/discrete-power-modules/general-purpose-and-low-vcesat-transistors/p2n2222a |

Important package note: transistor pinouts vary between 2N2222, PN2222, P2N2222A and metal-can TO-18 parts. Check the exact device in your hand before soldering.

## System Logic Flow

```text
Search coil inductance/loss changes
        |
        v
2N2222 Colpitts oscillator frequency shifts
        |
        v
CD4046B compares Colpitts oscillator against internal VCO feedback
        |
        v
PLL loop filter turns phase pulses into a slow control/error voltage
        |
        v
High-pass drift block removes very slow coil drift and can be reset to VREF
        |
        v
Two LM358 gain stages amplify changes around VREF
        |
        v
Auto-zero integrator slowly recentres baseline
        |
        v
Buffer drives display and audio boards
        |
        +--> dual LM3914 display: above/below VREF
        |
        +--> NE555 audio VCO: pitch changes with detection voltage
```

## Edge Connector Convention

Use keyed edge connectors if possible. Every board should carry the same power/control bus on one edge, then add board-specific signal pins as needed.

Suggested global bus pins:

| Pin | Net | Direction | Notes |
|---|---|---|---|
| A1 | +6V_REG | Board 1 -> all boards | Main regulated rail |
| A2 | VREF_3V | Board 1 -> boards 2, 3, 4, 5 | Buffered midpoint reference |
| A3 | 0V_A | Board 1 -> all boards | Analogue/signal ground |
| A4 | 0V_PWR | Board 1 -> boards 4, 5 | LED/audio return; join to 0V_A at Board 1 star point |
| A5 | ZERO_SW | Front panel -> boards 2, 3, 5 | Active when ZERO button is pressed |
| A6 | BLANK | Board 1 or 5 -> boards 4, 5 | Optional output mute after zero |
| A7 | VDET | Board 3 -> boards 4, 5 | Buffered detector voltage centred on VREF |
| A8 | HP_SIG | Board 2 -> board 3 | High-pass filtered PLL signal |
| A9 | PLL_CTRL_TP | Board 2 test output | CD4046 loop/control voltage before high-pass |
| A10 | 0V_SHIELD | Optional | Cable/shield/drain connection; bond at one point only |

For adjacent board-to-board links, use only the nets needed by that pair, but keep pin numbering consistent. Put 100nF decoupling from +6V_REG to 0V_A on every board at the connector entry.

## Board 1 - Power, +6V Regulation and VREF

Purpose:

```text
9V battery/input -> protected and smoothed +6V rail -> buffered +3V VREF
```

Use an L7806-class regulator, not a tiny 78L06, if the LED bargraphs are used in bar mode or if an 8 ohm speaker is driven. With a 9V battery and +6V output, heat is approximately:

```text
P_REG = (9V - 6V) x load current
```

At 150mA this is about 0.45W, so a TO-220 regulator is sensible.

### Board 1 Logic Diagram

```text
9V_IN
  |
  +-- power switch -- reverse protection diode or P-MOSFET -- F1/polyfuse
                                                      |
                                                      v
                                                L7806 regulator
                                                      |
                                            +6V_REG smoothed rail
                                                      |
                                                      +--> edge connector +6V_REG
                                                      |
                                           10k / 10k divider
                                                      |
                                                VREF raw 3.0V
                                                      |
                                                LM358 buffer
                                                      |
                                                VREF_3V output
```

### L7806 Pinout

For the common TO-220 L7806 package, front face toward you and leads downward:

| Pin | Function | Connection |
|---|---|---|
| 1 | INPUT | protected 9V input |
| 2 | GND | 0V star point |
| 3 | OUTPUT | +6V_REG |

Always verify the package drawing for the exact regulator variant.

### LM358 VREF Buffer Pinout

Use one half of an LM358 as a voltage follower for VREF.

| Pin | Function | Board 1 connection |
|---|---|---|
| 1 | OUT1 | VREF_3V buffered output |
| 2 | IN1- | connect to pin 1 |
| 3 | IN1+ | raw VREF divider midpoint |
| 4 | V- | 0V_A |
| 5 | IN2+ | tie to 0V_A if unused |
| 6 | IN2- | tie to pin 7 if unused |
| 7 | OUT2 | unused spare op-amp output |
| 8 | V+ | +6V_REG |

### Board 1 Components

| Ref | Value / part | Notes |
|---|---|---|
| J1 | 9V battery clip or DC input | observe polarity |
| SW1 | SPST power switch | in series with +9V |
| F1 | 250mA to 500mA polyfuse | optional but recommended |
| D1 | 1N5819 Schottky diode | simple reverse protection; P-MOSFET ideal diode is better |
| U1 | L7806CV or equivalent | +6V regulator, TO-220 preferred |
| C1 | 0.33uF ceramic/film | regulator input, close to U1 |
| C2 | 100uF electrolytic | bulk input smoothing |
| C3 | 0.1uF ceramic | regulator output, close to U1 |
| C4 | 220uF electrolytic | +6V rail smoothing |
| R1 | 10k | VREF divider top |
| R2 | 10k | VREF divider bottom |
| C5 | 10uF electrolytic | raw VREF smoothing |
| C6 | 100nF ceramic | raw VREF HF bypass |
| U2A | LM358 half | VREF buffer |
| C7 | 100nF ceramic | LM358 supply bypass |
| LED1 | power LED | optional |
| R3 | 2.2k to 4.7k | power LED resistor |

### Board 1 Edge Outputs

| Net | Goes to |
|---|---|
| +6V_REG | boards 2, 3, 4, 5 |
| VREF_3V | boards 2, 3, 4, 5 |
| 0V_A | boards 2, 3, 4, 5 |
| 0V_PWR | boards 4 and 5 high-current returns |
| ZERO_SW | boards 2, 3, 5 if the button is wired on the power/front-panel board |
| BLANK | boards 4 and 5 if the blanking timer is placed on Board 1 |

## Board 2 - Oscillator, CD4046B PLL/VCO and High-Pass Zero

Purpose:

```text
coil -> Colpitts oscillator -> CD4046B PLL -> loop filter -> high-pass drift block -> HP_SIG
```

This board should be physically quiet: keep the coil/tank wiring short, keep LED/audio currents off this board, and use a local ground return back to Board 1.

### Board 2 Logic Diagram

```text
0.5mH search coil + C1/C2 tank
        |
        v
2N2222 Colpitts oscillator around 80kHz to 82kHz
        |
        +-- small coupling capacitor / limiter --> CD4046B pin 14 SIG IN

CD4046B pin 4 VCO OUT ---------------------> pin 3 COMP IN

CD4046B pin 13 PC2 OUT -> 10k -> PLL_CTRL node -> CD4046B pin 9 VCO IN
                                      |
                                    100nF
                                      |
                                     0V

PLL_CTRL -> 1uF series capacitor -> HP node -> HP_SIG to Board 3
                                      |
                           500k + 1M trim to VREF_3V
                                      |
                          ZERO pole A shorts HP node to VREF_3V
```

### CD4046B Pinout and Wiring

TI CD4046B uses VDD on pin 16 and VSS on pin 8. The timing resistors on pins 11 and 12 go to VSS/0V in the TI pinout.

| Pin | Function | Board 2 connection |
|---|---|---|
| 1 | Phase pulses | optional lock/activity test point |
| 2 | Phase comparator I output | unused; leave open unless testing PC1 |
| 3 | Comparator input | connect to pin 4 VCO OUT |
| 4 | VCO output | feedback to pin 3; optional frequency test point |
| 5 | Inhibit | tie to 0V_A for normal operation |
| 6 | C1 timing capacitor terminal | Cvco 1nF to pin 7 |
| 7 | C2 timing capacitor terminal | Cvco 1nF to pin 6 |
| 8 | VSS | 0V_A |
| 9 | VCO input | PLL_CTRL loop-control node |
| 10 | Demodulator/source follower output | optional buffered PLL output test point; leave unloaded |
| 11 | R1 timing resistor | current bench setup: 14.7k fixed + 10k variable in series to 0V_A |
| 12 | R2 timing resistor | current bench setup: 22k to 0V_A; adjustable option below |
| 13 | Phase comparator II output | through 10k to PLL_CTRL |
| 14 | Signal input | oscillator signal input |
| 15 | Zener | unused; leave open |
| 16 | VDD | +6V_REG in original design; +9V in current bench setup |

### Colpitts Oscillator Components

| Ref | Value / part | Notes |
|---|---|---|
| Q1 | 2N2222 / PN2222 / P2N2222A NPN | verify pinout for actual package |
| L1 | 0.5mH search coil | about 5.5 to 6 ohm DC resistance |
| C8 | 6.8nF C0G/film | Colpitts tank capacitor |
| C9 | 22nF C0G/film | Colpitts tank capacitor |
| RC | 4.7k | collector resistor |
| RE | 1.2k | emitter resistor |
| R4 | 47k | base bias top to +6V_REG |
| R5 | 10k | base bias bottom to 0V_A |
| C10 | 100nF | base bias bypass if required |
| C11 | 47pF to 220pF | oscillator coupling into CD4046 pin 14 |
| R6 | 10k to 100k | optional input limiting/bias resistor at CD4046 pin 14 |

The previous measured build ran around 81.94kHz with the 0.5mH coil, 6.8nF and 22nF tank capacitors. Use the oscilloscope to tune the CD4046 VCO close to the no-target oscillator frequency before judging sensitivity.

### PLL and High-Pass Components

| Ref | Value / part | Notes |
|---|---|---|
| U3 | CD4046B | PLL and VCO |
| C12 | 1nF C0G | CD4046 VCO timing capacitor, pins 6-7 |
| R7 | 14.7k fixed + 10k variable | current bench setup; series connection from CD4046 pin 11 to 0V_A |
| R8 | 22k | current bench setup, CD4046 pin 12 to 0V_A; proposed adjustable replacement: 18k fixed + 10k trim in series |
| R9 | 10k | PC2 output pin 13 to PLL_CTRL |
| C13 | 100nF film/ceramic | PLL_CTRL to 0V_A loop filter |
| C14 | 1uF film or low-leakage electrolytic | high-pass series capacitor |
| R10 | 500k | high-pass bias to VREF |
| RV1 | 1M pot/trimmer | high-pass drift/sensitivity time constant |
| SW_ZERO_A | N.O. switch pole | HP node to VREF_3V |
| C15 | 100nF | CD4046 local supply decoupling |
| C16 | 10uF | local +6V bulk capacitor |

### Board 2 Bench Findings - 9V Supply and 87kHz Coil

The current reported measurements and settings are:

| Item | Value / observation |
|---|---|
| CD4046 supply | 9V between pin 16 and pin 8 |
| Coil oscillator frequency | 87kHz |
| Pin 11 timing resistance | 14.7k fixed + 10k variable in series; actual variable setting not recorded |
| Pin 12 timing resistance | 22k |
| Observed lock range | 77kHz to 87kHz: 10kHz wide, midpoint 82kHz |
| Timing capacitor | design value is 1nF between pins 6 and 7; confirm the fitted value during testing |

The coil currently sits at the upper lock limit, leaving little headroom for an upward frequency shift. If the measured width stays at 10kHz, the desired centred range is approximately **82kHz to 92kHz**. These endpoints are a calibration target, not a verified result.

Pin 11's R1 sets the control-dependent timing current and mainly adjusts the tuning span. Pin 12's R2 adds an offset current and sets the minimum-frequency offset. Reducing R2 shifts the range upward; reducing R1 generally widens the tuning span. Both timing resistors return to **0V_A / pin 8**, not the positive supply or the analogue midpoint reference.

Earlier simple RC estimates are not validated lock limits for this build. Supply voltage, the fitted capacitor, chip variation, control-voltage loading and input waveform all affect the result. Use measured VCO endpoints and lock tests to establish the actual range.

### Centre the VCO on the Coil Frequency

1. Keep the coil stationary and away from metal, and measure its no-target frequency (currently 87kHz). Use the actual PLL supply voltage for calibration.
2. Temporarily disconnect pin 9 from the PLL_CTRL loop-filter node. Hold pin 9 at half the PLL supply: **4.5V for a 9V supply**, using a divider or potentiometer across that supply. Do not use VREF_3V for this 9V calibration.
3. Measure pin 4 with an oscilloscope or frequency counter. Adjust the timing resistances until the VCO runs at the measured coil frequency.
4. To shift the present range upward, reduce R2 on pin 12. A proposed adjustable replacement is **18k fixed + 10k trimmer in series to 0V_A**, initially set to 22k total. Wire the trimmer as a variable resistor with its wiper joined to one end terminal. Adjust R1 on pin 11 if the span also needs changing, then recheck the centre.
5. Remove the temporary half-supply connection and reconnect pin 9 to PLL_CTRL. With the PLL locked to the no-target coil, check that pin 9 settles near 4.5V.
6. Verify the lower and upper lock limits by slowly sweeping a suitable test input at pin 14 and allowing the loop to settle. Confirm that pin 4 follows the input with a stable phase relationship. Equal control-voltage headroom does not guarantee exactly equal frequency margins; measure both endpoints.

To distinguish VCO limits from a loop/input problem, disconnect pin 9 from the loop filter and sweep it independently from 0V to 9V, recording pin 4's frequency. If this standalone range is much wider than the observed lock range, check pin 14's waveform, loop-filter loading, comparator selection and settling time. Pin 9 approaching the supply rails at the lock limits supports a VCO-range limitation; a restricted voltage swing suggests another limitation.

### Why Phase Comparator II Is Used

The phase comparator compares the coil signal at pin 14 with VCO feedback from pin 4 to pin 3. Its filtered output adjusts pin 9 until the VCO tracks the coil. Changes in this control voltage feed the detector's high-pass and amplifier stages.

| Comparator | Output | Relevant behaviour |
|---|---|---|
| I (PC1) | pin 2 | XOR detector; better noise rejection, but duty cycle affects operation, capture depends on the loop filter, and harmonic locking is possible |
| II (PC2) | pin 13 | Edge-controlled phase/frequency detector; less dependent on duty cycle and avoids harmonic locking; suitable for tracking the coil frequency |

Board 2 uses **PC2: pin 13 -> 10k loop-filter resistor -> PLL_CTRL -> pin 9**. Leave pin 2 open. Both comparators are inside the CD4046; the output connected to the loop filter selects which one is used. For PC2, the ideal steady-state capture and lock ranges cover the VCO tuning range. The filter still affects acquisition time and transient stability, so a fast sweep can understate the usable range.

Manufacturer reference: [TI CD4046B application report](https://www.ti.com/lit/an/scha002a/scha002a.pdf), sections 3.1 and 3.2, Table 4 and Figure 9.

High-pass cutoff estimate:

```text
fc = 1 / (2 x pi x C14 x Rbias)

With C14 = 1uF and Rbias about 1.5Mohm:
fc about 0.1Hz
```

### Board 2 Edge Connections

| Net | Direction | Notes |
|---|---|---|
| +6V_REG | in | from Board 1 |
| VREF_3V | in | biases high-pass reset point |
| 0V_A | in | from Board 1 |
| ZERO_SW | in | drives isolated zero pole/contact |
| HP_SIG | out | to Board 3 amp input |
| PLL_CTRL_TP | out/test | useful for scope checks |

## Board 3 - Amplifiers, Auto-Zero Integrator and Buffer

Purpose:

```text
HP_SIG -> 10x non-inverting amp -> 10x inverting amp -> buffer -> VDET
                         ^                 |
                         |                 v
                         +------- slow auto-zero correction
```

This board is the main low-level analogue board. Keep it away from the LED and speaker wiring.

### Board 3 Logic Diagram

```text
HP_SIG from Board 2
  |
  v
U4A LM358 non-inverting gain around VREF
  gain = 1 + 90k/10k = 10
  |
  v
U4B LM358 inverting gain around VREF
  gain = -100k/10k = -10
  summing node also accepts trim and auto-zero correction
  |
  +-----------------> U5B buffer -> VDET to boards 4 and 5
  |
  v
U5A slow integrator compares Stage 2 output to VREF
  |
  +-- 1M feedback correction into U4B summing node

ZERO pole B shorts/clears integrator capacitor
```

### LM358 Pinout

| Pin | Function |
|---|---|
| 1 | op-amp A output |
| 2 | op-amp A inverting input |
| 3 | op-amp A non-inverting input |
| 4 | V- / 0V |
| 5 | op-amp B non-inverting input |
| 6 | op-amp B inverting input |
| 7 | op-amp B output |
| 8 | V+ |

### U4 LM358 Wiring - Gain Stages

| Pin | Connection |
|---|---|
| U4 pin 1 | Stage 1 output |
| U4 pin 2 | Stage 1 inverting node |
| U4 pin 3 | HP_SIG from Board 2 |
| U4 pin 4 | 0V_A |
| U4 pin 5 | VREF_3V |
| U4 pin 6 | Stage 2 summing node |
| U4 pin 7 | Stage 2 output |
| U4 pin 8 | +6V_REG |

Stage 1:

```text
HP_SIG ------------------------ U4 pin 3
U4 pin 2 -- 10k -- VREF_3V
U4 pin 2 -- 90k -- U4 pin 1
```

Stage 2:

```text
U4 pin 1 -- 10k -- U4 pin 6
U4 pin 7 --100k -- U4 pin 6
U4 pin 5 --------- VREF_3V
```

Trim injection:

```text
+6V_REG -- 100k trim pot -- 0V_A
wiper -- 100k -- U4 pin 6
```

Set the trim so no-target Stage 2 output is close to VREF_3V before raising sensitivity.

### U5 LM358 Wiring - Integrator and Buffer

| Pin | Connection |
|---|---|
| U5 pin 1 | integrator output |
| U5 pin 2 | integrator inverting input |
| U5 pin 3 | VREF_3V |
| U5 pin 4 | 0V_A |
| U5 pin 5 | Stage 2 output from U4 pin 7 |
| U5 pin 6 | buffer inverting input, tied to U5 pin 7 |
| U5 pin 7 | VDET buffered output |
| U5 pin 8 | +6V_REG |

Integrator:

```text
Stage 2 output -- 1M -- U5 pin 2
U5 pin 1 -------- 10uF -------- U5 pin 2
U5 pin 3 ---------------------- VREF_3V
U5 pin 1 -- 1M -- U4 pin 6 summing node
```

Use a non-polar film capacitor for the integrator if practical. If using electrolytic, test polarity during operation before final build.

Buffer:

```text
U4 pin 7 Stage 2 output -> U5 pin 5
U5 pin 6 tied to U5 pin 7
U5 pin 7 = VDET output
```

### Board 3 Components

| Ref | Value / part | Notes |
|---|---|---|
| U4 | LM358 | Stage 1 and Stage 2 |
| U5 | LM358 or rail-to-rail dual op-amp | integrator and buffer |
| R11 | 10k | Stage 1 gain to VREF |
| R12 | 90k | Stage 1 feedback |
| R13 | 10k | Stage 2 input resistor |
| R14 | 100k | Stage 2 feedback |
| RV2 | 100k trim | manual baseline trim between +6V and 0V |
| R15 | 100k | trim wiper injection resistor |
| R16 | 1M | integrator input resistor |
| C17 | 10uF | integrator capacitor |
| R17 | 1M | integrator correction into Stage 2 summing node |
| SW_ZERO_B | N.O. switch pole | clears integrator capacitor |
| R18 | 100 ohm to 1k | VDET output isolation resistor |
| C18, C19 | 100nF each | one per LM358 package |
| C20 | 10uF | local +6V bulk capacitor |

### Board 3 Edge Connections

| Net | Direction | Notes |
|---|---|---|
| +6V_REG | in | from Board 1 |
| VREF_3V | in | all amplifier references |
| 0V_A | in | analogue ground |
| ZERO_SW | in | integrator reset pole |
| HP_SIG | in | from Board 2 |
| VDET | out | to Board 4 and Board 5 |

## Board 4 - Positive/Negative LM3914 Bargraph Display

Purpose:

```text
VDET -> positive bargraph
VDET -> mirror amplifier -> negative bargraph
VREF + deadband sets zero gap
```

Board 4 is intentionally separate because LED currents can create ground bounce. Return LED current to 0V_PWR and join it to 0V_A only at the Board 1 star point.

### Board 4 Logic Diagram

```text
VDET from Board 3
   |
   +-- 1k -----------------------> U7 LM3914 pin 5
   |                                positive display
   |
   +-- U6A mirror around VREF ----> U8 LM3914 pin 5
                                    negative display

VDB = VREF + deadband ------------> U7 pin 4 and U8 pin 4
VFS = VREF + full-scale span -----> U7 pin 6 and U8 pin 6
```

Signal convention:

```text
VREF = 3.00V no-target
VDB  = 3.10V starting deadband
VFS  = 4.20V starting full-scale reference

VDET above 3.10V lights U7.
VDET below 2.90V makes the mirror signal rise above 3.10V and lights U8.
```

Mirror amplifier:

```text
VMIRROR = (2 x VREF) - VDET

VDET 2.80V -> VMIRROR 3.20V
VDET 3.00V -> VMIRROR 3.00V
VDET 3.20V -> VMIRROR 2.80V
```

### U6 / U10 LM358 Display Amplifiers

Use U6A as the signal mirror amplifier. Use U6B and U10A as low-impedance buffers for the LM3914 reference nodes. This prevents the two LM3914 internal divider strings from pulling the deadband and full-scale trimmers away from their set voltages.

| Pin | Connection |
|---|---|
| 1 | VMIRROR output |
| 2 | inverting input |
| 3 | VREF_3V |
| 4 | 0V_A |
| 5 | VDB trim wiper |
| 6 | tie to pin 7 |
| 7 | VDB buffered output |
| 8 | +6V_REG |

Mirror wiring:

```text
VDET -- 100k -- U6 pin 2
U6 pin 1 -- 100k -- U6 pin 2
U6 pin 3 ---------- VREF_3V
U6 pin 1 ---------- VMIRROR
```

Reference buffer wiring:

```text
U6 pin 5  <--- VDB trim wiper
U6 pin 6  <--- tie to U6 pin 7
U6 pin 7  ---> VDB buffered output to both LM3914 pin 4 RLO pins

U10 pin 3 <--- VFS trim wiper
U10 pin 2 <--- tie to U10 pin 1
U10 pin 1 ---> VFS buffered output to both LM3914 pin 6 RHI pins

U10 pin 4 ---> 0V_A
U10 pin 8 ---> +6V_REG
Unused U10B: pin 5 to 0V_A, pin 6 tied to pin 7
```

### LM3914 PDIP Pinout

The LM3914 18-pin PDIP pinout, top view:

| Pin | Function | Board 4 connection |
|---|---|---|
| 1 | LED 1 output | LED1 cathode |
| 2 | V- / GND | 0V_PWR near LED return; reference back to 0V_A star |
| 3 | V+ | +6V_REG |
| 4 | RLO, divider low end | VDB, about 3.10V |
| 5 | Signal input | U7: VDET; U8: VMIRROR |
| 6 | RHI, divider high end | VFS, about 4.20V |
| 7 | REF OUT | RSET to pin 8 |
| 8 | REF ADJ | 0V via RSET lower end |
| 9 | Mode select | tie to pin 3 for bar mode; leave open for dot mode |
| 10 | LED 10 output | LED10 cathode |
| 11 | LED 9 output | LED9 cathode |
| 12 | LED 8 output | LED8 cathode |
| 13 | LED 7 output | LED7 cathode |
| 14 | LED 6 output | LED6 cathode |
| 15 | LED 5 output | LED5 cathode |
| 16 | LED 4 output | LED4 cathode |
| 17 | LED 3 output | LED3 cathode |
| 18 | LED 2 output | LED2 cathode |

LED wiring:

```text
+6V_REG LED rail -> LED anodes
LED cathodes ----> LM3914 output pins
```

The LM3914 outputs are current-regulated sinks. Individual LED resistors are not normally required.

### Deadband and Scale References

Create two buffered reference voltages:

```text
VDB = VREF + deadband = about 3.10V
VFS = VREF + full-scale span = about 4.20V
```

Simple prototype reference network:

```text
+6V_REG -- 10k trim -- VREF_3V
             |
             +-- wiper buffered as VDB, adjust 3.05V to 3.25V

+6V_REG -- 20k trim -- VREF_3V
             |
             +-- wiper buffered as VFS, adjust 3.5V to 4.4V
```

Start with VDB = 3.10V and VFS = 4.20V.

```text
Each LED step = (VFS - VDB) / 10
With 3.10V to 4.20V, each step is about 110mV.
```

Increase VDB if the display flickers around zero. Lower VFS if the display barely moves; raise VFS if it saturates too easily.

### LM3914 LED Current Setting

For each LM3914:

```text
pin 7 REF OUT -- RSET -- pin 8 REF ADJ
pin 8 REF ADJ ---------- 0V
```

Starting values:

| RSET | Approx LED current | Use |
|---|---|---|
| 4.7k | about 2.7mA | recommended for battery/bar mode |
| 3.3k | about 3.8mA | brighter |
| 2.2k | about 5.7mA | bright, higher current |

In bar mode, two fully lit LM3914 displays can draw a lot of current. Dot mode is much friendlier to a 9V battery.

### Board 4 Components

| Ref | Value / part | Notes |
|---|---|---|
| U6 | LM358 | mirror amplifier and VDB buffer |
| U10 | LM358 | VFS buffer; spare half available |
| U7 | LM3914 | positive display |
| U8 | LM3914 | negative display |
| R19, R20 | 100k | mirror amplifier input/feedback |
| R21, R22 | 1k | series input resistors to LM3914 pin 5 |
| RV3 | 10k trim | VDB deadband setting |
| RV4 | 20k trim | VFS full-scale setting |
| R23, R24 | 4.7k | LM3914 LED current set, one per LM3914 |
| C21, C22, C23, C30 | 100nF | local bypass per IC |
| C24 | 10uF | local +6V display bulk |
| C25 | 2.2uF to 10uF | LED anode rail damping |
| LED1-LED20 | LEDs | arrange negative side, centre gap, positive side |

Suggested physical LED order:

```text
negative side                 deadband                 positive side
U8 LED10 ... U8 LED1          no LEDs                  U7 LED1 ... U7 LED10
```

Because Stage 2 is inverting, verify final polarity during calibration before labelling the two sides "higher frequency" and "lower frequency".

### Board 4 Edge Connections

| Net | Direction | Notes |
|---|---|---|
| +6V_REG | in | LED and IC supply |
| VREF_3V | in | mirror/reference centre |
| 0V_A | in | signal reference |
| 0V_PWR | in | LED current return |
| VDET | in | from Board 3 |
| BLANK | in | optional LED blanking control |

## Board 5 - Audio Output Stage

Purpose:

```text
VDET -> NE555 control voltage -> variable tone -> transistor driver -> speaker/piezo
```

For first tests, a piezo sounder or high-impedance earpiece is kinder to the battery and regulator than an 8 ohm speaker. If using an 8 ohm speaker, keep the driver current pulses off the analogue ground.

### Board 5 Logic Diagram

```text
VDET from Board 3 -> scaling/limit resistor -> NE555 pin 5 CONTROL

NE555 astable:
  pins 2 and 6 tied together
  timing capacitor from pins 2/6 to 0V
  RA from +6V to pin 7
  RB from pin 7 to pins 2/6

pin 3 output -> base resistor -> 2N2222 low-side driver -> speaker/piezo

BLANK or ZERO reset -> transistor pulls NE555 pin 4 RESET low briefly
```

### NE555 Pinout and Wiring

| Pin | Function | Board 5 connection |
|---|---|---|
| 1 | GND | 0V_PWR |
| 2 | TRIG | tie to pin 6 |
| 3 | OUT | to speaker driver base resistor |
| 4 | RESET | 10k pull-up to +6V_REG; optional blanking transistor pulls low |
| 5 | CONTROL | VDET through 10k; 10nF to 0V optional |
| 6 | THRESH | tie to pin 2 |
| 7 | DISCH | RA/RB timing node |
| 8 | VCC | +6V_REG |

Astable timing:

```text
+6V_REG -- RA 1k -- pin 7
pin 7 -- RB 10k pot + 2.2k fixed -- pins 2/6
pins 2/6 -- Ctiming 10nF -- 0V_PWR
pin 5 CONTROL -- 10k -- VDET
pin 5 CONTROL -- 10nF -- 0V_PWR if the tone is jittery
```

### Speaker Driver

Low-side NPN driver:

```text
NE555 pin 3 -- 1k -- base of Q2 2N2222
Q2 emitter -------- 0V_PWR
Q2 collector ------ speaker negative
speaker positive -- +6V_REG
```

For an inductive speaker, add a diode across the speaker:

```text
diode cathode -> +6V_REG
diode anode   -> Q2 collector
```

A small series resistor, 22 ohm to 100 ohm, can reduce current and harshness with low-impedance speakers.

### Output Blanking Delay

Blanking should mute outputs without disturbing the PLL or amplifier baseline.

```text
ZERO_SW pressed -> charges Cblank
Cblank discharges through Rblank
BLANK high -> pulls NE555 RESET low and optionally blanks LM3914 LEDs
```

Starting circuit:

```text
+6V_REG -- diode -- BLANK node
ZERO_SW -------------+
                     |
                   Cblank 10uF
                     |
                    0V

BLANK node -- 100k -- 0V
```

Use an NPN transistor to pull NE555 pin 4 low while BLANK is high:

```text
BLANK -- 47k -- base Q3
Q3 emitter ---- 0V_PWR
Q3 collector -- NE555 pin 4 RESET
NE555 pin 4 --- 10k --- +6V_REG
```

Approximate blank time:

```text
t about Rblank x Cblank = 100k x 10uF = about 1 second
```

### Board 5 Components

| Ref | Value / part | Notes |
|---|---|---|
| U9 | NE555 or LM555 | audio astable |
| RA | 1k | timing resistor |
| RB | 10k pot + 2.2k fixed | pitch range setting |
| C26 | 10nF | timing capacitor |
| R25 | 10k | VDET into pin 5 CONTROL |
| C27 | 10nF | optional pin 5 bypass |
| R26 | 10k | RESET pull-up |
| Q2 | 2N2222 / PN2222 / P2N2222A | speaker driver |
| R27 | 1k | base resistor |
| SPK1 | piezo or 8 ohm speaker | piezo preferred for battery tests |
| D2 | 1N4148 or 1N5819 | flyback/clamp for magnetic speaker |
| R28 | 22 ohm to 100 ohm | optional speaker current limiting |
| Q3 | 2N2222 | blanking reset transistor |
| R29 | 47k | BLANK to Q3 base |
| C28 | 100nF | NE555 supply bypass |
| C29 | 10uF | local +6V bulk |

### Board 5 Edge Connections

| Net | Direction | Notes |
|---|---|---|
| +6V_REG | in | NE555 and speaker supply |
| 0V_PWR | in | speaker current return |
| 0V_A | in | optional signal reference; join locally through careful layout only |
| VDET | in | from Board 3 |
| BLANK | in | mutes audio after zero |
| ZERO_SW | in | if blanking timer is placed on Board 5 |

## Between-Board Connection Summary

### Board 1 to Board 2

| Net | Purpose |
|---|---|
| +6V_REG | CD4046B and oscillator supply |
| VREF_3V | high-pass bias/reset reference |
| 0V_A | oscillator/PLL ground |
| ZERO_SW | high-pass zero command |
| PLL_CTRL_TP | optional return test point to front panel |

### Board 2 to Board 3

| Net | Purpose |
|---|---|
| HP_SIG | high-pass filtered PLL signal |
| +6V_REG | amp board supply, if daisy-chained |
| VREF_3V | amplifier reference |
| 0V_A | analogue ground |
| ZERO_SW | integrator zero command |

### Board 3 to Board 4

| Net | Purpose |
|---|---|
| VDET | display signal centred on VREF |
| +6V_REG | display supply |
| VREF_3V | display centre/mirror reference |
| 0V_A | signal reference |
| 0V_PWR | LED current return |
| BLANK | optional display mute |

### Board 3 to Board 5

| Net | Purpose |
|---|---|
| VDET | audio pitch control voltage |
| +6V_REG | NE555 and driver supply |
| 0V_PWR | audio current return |
| BLANK | audio mute after zero |

## Zero Button Wiring

Use one physical ZERO button, but keep the reset functions electrically isolated. A 3-pole normally-open momentary switch is ideal:

| Pole | Action |
|---|---|
| A | Board 2 HP node to VREF_3V |
| B | Board 3 integrator capacitor reset |
| C | Board 5 or Board 1 blanking timer trigger |

Do not use one single-pole switch to tie the high-pass node and integrator capacitor together. They should reset at the same time mechanically, not become the same electrical node.

Press ZERO only with the coil still and away from metal. The blanking delay hides the visible/audible reset transient; it does not make a moving or target-present zero calibration meaningful.

## Test Points

Recommended test points on pin headers:

| Test point | Board | Expected signal |
|---|---|---|
| TP1 +6V_REG | 1 | stable +6V |
| TP2 VREF_3V | 1 | stable +3V |
| TP3 OSC_OUT | 2 | about 80kHz to 82kHz oscillator waveform |
| TP4 CD4046_VCO_OUT | 2 | square wave from CD4046 pin 4 |
| TP5 PLL_CTRL | 2 | slow PLL control voltage |
| TP6 HP_SIG | 2/3 | VREF-centred drift-blocked signal |
| TP7 STAGE1_OUT | 3 | VREF-centred amplified signal |
| TP8 STAGE2_OUT | 3 | VREF-centred inverted amplified signal |
| TP9 VDET | 3/4/5 | buffered detector output |
| TP10 VMIRROR | 4 | mirrored display signal |
| TP11 AUDIO_OUT | 5 | NE555 output square wave |

## Build Notes

- Keep Board 2 physically away from Board 4 and Board 5.
- Run LED and speaker currents through 0V_PWR, not through the oscillator/amp ground return.
- Use a single 0V star point on Board 1.
- Decouple every IC locally with 100nF close to its supply pins.
- If using bar mode on both LM3914s, choose low LED current first. Dot mode is much better for battery life.
- Label display polarity only after measurement. Because the amplifier chain includes an inverting Stage 2, the final VDET polarity may be opposite to the raw PLL control-voltage movement.
- Before connecting the display/audio boards, prove Board 2 and Board 3 on the oscilloscope: oscillator frequency, CD4046 lock, PLL_CTRL movement, HP_SIG reset, and VDET centred near VREF.
