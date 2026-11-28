# Metal Detector - Five Veroboard Working Design

This README is the current build reference for a single-coil PLL metal detector split across five independent veroboards joined with edge connectors.

Current architecture:

```text
Board 1: power input, +6V regulator, VREF midpoint, separate PLL supply feed, 0V star
Board 2: 2N2222 Colpitts oscillator, CD4046B PLL/VCO, loop filter, high-pass zero
Board 3: first amp, second amp, auto-zero integrator feeding Stage 1, output buffer
Board 4: positive/negative LM3914 bargraph display with mirror amplifier and deadband
Board 5: local control buffer, NE555 audio VCO and speaker/piezo driver
```

The detector is centred around a regulated +6V rail. The analogue midpoint reference is:

```text
VREF = +3.0V nominal
```

Board 2 bench update (28 November 2026): the CD4046B runs from **9V**, with **about 37k ohm total on pin 11** (20k fixed + 20k variable, set to about 17k) and **147k ohm total on pin 12**, both returning to pin 8 / 0V_A. The reported usable range is **about 9kHz**, encompassing the **81kHz small coil** and **87kHz large coil**. The reported "37khz" resistor setting is interpreted here as **37k ohm**, not a frequency. These measured settings supersede earlier resistor estimates; exact range endpoints and the fitted timing capacitor still need recording.

The current wiring uses a separate **+9V_PLL** feed for the CD4046B; **+6V_REG** still powers the analogue/display/audio stages and the documented Colpitts bias network. Confirm the actual Colpitts supply on the bench before changing its bias. **VREF_3V stays at 3V**. Half the PLL supply is **4.5V**, used only for VCO calibration, not as the downstream signal reference.

This is a wiring and functional build reference, not a verified hole-by-hole stripboard layout. No complete five-board track-cut/component-placement drawings are supplied. The 28 November development log also mentions a combined output board; the connector definitions below retain separate display and audio boards, which can share one physical board if their return paths remain separate.

No-target detector signal sits close to VREF. Target events move the signal above or below VREF depending on the direction of the PLL frequency error and the inversion through the amplifier chain.

## Official Datasheet References

Use these manufacturer datasheets as the pinout authority:

| Device | Function in this project | Official source |
|---|---|---|
| L7806 / L78 series | +6V regulator | STMicroelectronics L78 datasheet: https://www.st.com/resource/en/datasheet/l78.pdf |
| CD4046B | PLL, phase comparators, VCO | [Local TI CD4046B datasheet](Tech%20manuals/cd4046b.pdf); [official TI source](https://www.ti.com/lit/ds/symlink/cd4046b.pdf) |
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
| A1 | +6V_REG | Board 1 -> boards 2, 3, 4, 5 | Analogue/output rail; Board 2 oscillator only, not CD4046 pin 16 |
| A2 | VREF_3V | Board 1 -> boards 2, 3, 4 | Buffered analogue midpoint; not the 9V PLL calibration voltage |
| A3 | 0V_A | Board 1 -> all boards | Analogue/signal ground |
| A4 | 0V_PWR | Board 1 -> boards 4, 5 | LED/audio return; join to 0V_A at Board 1 star point |
| A5 | ZERO_SW | Front-panel pole C -> Board 5 | Switched +6V blanking trigger only; no direct analogue reset connection |
| A6 | BLANK | Board 5 -> optional Board 4 interface | Board 5 owns timer; high mutes audio; display needs separate blanking hardware |
| A7 | VDET | Board 3 -> boards 4, 5 | Buffered detector voltage centred on VREF |
| A8 | HP_SIG | Board 2 -> board 3 | High-pass filtered PLL signal |
| A9 | PLL_CTRL_TP | Board 2 test output | CD4046 loop/control voltage before high-pass |
| A10 | 0V_SHIELD | Optional | Cable/shield/drain connection; bond at one point only |
| A11 | +9V_PLL | Single PLL supply source -> Board 2 | CD4046 pin 16; never bridge to A1 |
| A12 | HP_ZERO | Board 2 -> front-panel pole A | HP node; pole A closes A12 to A2 VREF_3V |
| A13 | INT_RESET_OUT | Board 3 -> front-panel pole B | U5 pin 1, one side of integrator capacitor |
| A14 | INT_RESET_SUM | Board 3 -> front-panel pole B | U5 pin 2, other side of integrator capacitor; keep leads short |

For adjacent board-to-board links, populate only the required nets and retain these contact numbers; unused contacts are no-connect, not grounds. Define pin 1 and connector viewing direction on both mating halves. All IC pin tables below are top views; copper-side stripboard views are mirrored. Put 100nF at each IC supply pair, and local bulk capacitance at connector entry. On Board 5, return timer/driver bypass capacitors to 0V_PWR. Keep A12-A14 analogue reset wiring away from A5/A6, LED currents and audio.

## Board 1 - Power, +6V Regulation and VREF

Purpose:

```text
9V battery/input -> protected and smoothed +6V rail -> buffered +3V VREF
Separate nominal 9V PLL feed ----------------------> +9V_PLL to Board 2
```

Use an L7806-class regulator, not a tiny 78L06, if the LED bargraphs are used in bar mode or if an 8 ohm speaker is driven. With a 9V battery and +6V output, heat is approximately:

```text
P_REG = (9V - 6V) x load current
```

At 150mA this is about 0.45W, so a TO-220 regulator is sensible.

The L7806 needs input headroom: a discharged 9V battery, protection-diode drop and speaker pulses can cause dropout. Check +6V_REG and VREF under load. Provide +9V_PLL from either the protected input (nominal and battery-dependent) or one external stable 9V source, with its negative joined to the Board 1 star. Do not connect two positive supply sources together. Measure the voltage at CD4046 pins 16-8; the bench settings were obtained at 9V, not at a guaranteed regulated voltage from a PP3 battery.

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
| VREF_3V | boards 2, 3, 4 |
| +9V_PLL | Board 2 CD4046 supply only; separately wired from +6V_REG |
| 0V_A | boards 2, 3, 4, 5 |
| 0V_PWR | boards 4 and 5 high-current returns |
| ZERO_SW | front-panel pole C switched +6V feed to Board 5 only |
| BLANK | Board 5 timer output; optional return to a Board 4 blanking interface |

## Board 2 - Oscillator, CD4046B PLL/VCO and High-Pass Zero

Purpose:

```text
coil -> Colpitts oscillator -> CD4046B PLL -> loop filter -> high-pass drift block -> HP_SIG
```

This board should be physically quiet: keep the coil/tank wiring short, keep LED/audio currents off this board, and use a local ground return back to Board 1.

### Board 2 Logic Diagram

```text
Selected search coil + C8/C9 tank
        |
        v
2N2222 Colpitts oscillator: small coil about 81kHz; large coil about 87kHz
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
| 10 | Demodulator/source follower output | leave open if unused; if used, fit load resistor >=10k to 0V_A; output has an offset from pin 9 |
| 11 | R1 timing resistor | 20k fixed + 20k variable in series to 0V_A, about 37k total |
| 12 | R2 timing resistor | 147k total to 0V_A |
| 13 | Phase comparator II output | through 10k to PLL_CTRL |
| 14 | Signal input | oscillator signal input |
| 15 | Zener | unused; leave open |
| 16 | VDD | +9V_PLL in current build; not +6V_REG |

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

These component values are a starting list, not a complete transistor netlist: the collector/base/emitter tank connections and any optional squarer still need a checked schematic before laying out strips. Confirm the actual coil inductance and transistor package; do not assume the two coils have identical inductance. Pin 14 can accept an AC-coupled signal through its internal bias amplifier, but coupling-capacitance/input-resistance attenuation and waveform amplitude must be checked at 81-87kHz. Avoid arbitrary DC bias resistors that defeat that bias. Pin 3 receives the direct CMOS signal from pin 4.

### PLL and High-Pass Components

| Ref | Value / part | Notes |
|---|---|---|
| U3 | CD4046B | PLL and VCO |
| C12 | 1nF C0G | CD4046 VCO timing capacitor, pins 6-7 |
| R7 | 20k fixed + 20k variable | pin 11 to 0V_A; set to about 37k total (variable portion about 17k) |
| R8 | 147k total | pin 12 to 0V_A; measured bench setting; 100k + 47k series is one fixed implementation |
| R9 | 10k | PC2 output pin 13 to PLL_CTRL |
| C13 | 100nF film/ceramic | PLL_CTRL to 0V_A loop filter |
| C14 | 1uF film preferred | high-pass series capacitor; voltage across it can reverse with coil/control setting |
| R10 | 500k | high-pass bias to VREF |
| RV1 | 1M pot/trimmer | high-pass drift/sensitivity time constant |
| SW_ZERO_A | N.O. switch pole | HP node to VREF_3V |
| C15 | 100nF | directly between CD4046 pins 16 and 8 on +9V_PLL |
| C16 | 10uF, >=16V rating | local +9V_PLL bulk; add separate oscillator +6V bypass |

### Board 2 Bench Findings - 9V Supply and Two Coils

The current reported measurements and settings are:

| Item | Value / observation |
|---|---|
| CD4046 supply | 9V between pin 16 and pin 8 |
| Small-diameter coil | about 81kHz, no target |
| Large-diameter coil | about 87kHz, no target |
| Pin 11 timing resistance | about 37k ohm total: 20k fixed + 20k variable, set to about 17k |
| Pin 12 timing resistance | 147k ohm total |
| Reported usable range | about 9kHz, encompassing both coils; exact endpoints not yet recorded |
| Timing capacitor | design value is 1nF between pins 6 and 7; confirm the fitted value during testing |

The coils are 6kHz apart, so a shared 9kHz range leaves only 3kHz of combined frequency margin. If centred at 84kHz, a symmetric range would be **79.5kHz to 88.5kHz**, leaving 1.5kHz outside each coil frequency. These endpoints are an illustrative target, not measured limits. Record the actual margins for each coil, including warm-up drift and large nearby targets. A shared setting cannot put both 81kHz and 87kHz at pin 9 = 4.5V; alternatively use coil-specific timing presets and recalibrate after switching.

Earlier trials included a 77-87kHz range and a wider roughly 90.5-137kHz range, with an apparent pin 13 voltage step near 91.4kHz. They are historical observations, not the limits of this resistor setup. Pin 13 is the pulsed/three-state comparator output; measure **PLL_CTRL at pin 9 after R9** for the detector transfer curve. Confirm true lock from a stable phase relationship between pins 14 and 4, rather than a similar frequency reading alone. The cause of the earlier step has not been established.

Pin 11's R1 sets the control-dependent timing current and mainly adjusts the tuning span. Increasing R1 generally narrows the span. Pin 12's R2 adds an offset current and sets the minimum-frequency offset: increasing R2 lowers the range, and reducing R2 raises it. Both timing resistors return to **0V_A / pin 8**, not the positive supply or the analogue midpoint reference. Both adjustments can change the frequency at 4.5V, so recheck after either change. Treat the reported 37k/147k/9kHz combination as bench evidence; do not replace it with earlier simple resistor-scaling estimates. Confirm the fitted capacitor and record the standalone VCO curve if the span differs from expectations.

Earlier simple RC estimates are not validated lock limits for this build. Supply voltage, the fitted capacitor, chip variation, control-voltage loading and input waveform all affect the result. Use measured VCO endpoints and lock tests to establish the actual range.

### Calibrate the VCO and Check Both Coils

1. Keep each coil stationary and away from metal; record its warmed-up no-target frequency and the supply measured at pins 16-8.
2. Start with R7 about 37k total and R8 147k total. Wire any timing trimmer as a variable resistor with its wiper joined to one end terminal. Measure resistance with power off and isolate one end if parallel paths affect the reading.
3. Temporarily disconnect pin 9 from PLL_CTRL. Connect a separate 10k calibration pot across +9V_PLL and 0V_A, with its wiper to pin 9. Measure and set **4.5V for a 9V supply**. Do not connect this wiper to pin 13 or use VREF_3V as the calibration midpoint.
4. Measure pin 4. For one shared two-coil setting, about **84kHz at 4.5V** is a starting target; for a coil-specific setting use that coil's measured frequency. Preserve the reported resistor settings if both coils already have suitable margins; change R8 only as needed and verify the span after any R7 adjustment.
5. Sweep the calibration voltage within 0-9V and record pin 4 frequency, especially near the low-voltage nonlinear region. Record actual endpoints and the voltage corresponding to 81kHz and 87kHz; do not infer a symmetric frequency range from half supply alone.
6. Remove the calibration-pot connection and reconnect pin 9 to PLL_CTRL. Test both coils, record their pin 9 voltages and check that neither sits near a rail or the earlier step region. Press ZERO with the newly selected coil still and away from metal.
7. To measure lock endpoints with a generator, disconnect the Colpitts signal from pin 14 before injecting the suitable test signal. Sweep slowly in both directions, allow settling, and confirm that pin 4 follows pin 14 with a stable phase relationship. Check response, ringing and re-acquisition with the existing 10k/100nF loop filter.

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

With RV1 at its low end, Rbias is about 500k and fc is about 0.32Hz. An LM358's input bias current through this high resistance can create a significant offset before the 100x amplifier chain; check Stage 1 headroom, not just the final zero. A low-input-bias amplifier compatible with the actual 6V supply and signal range may be needed. Startup, loss of lock, coil changes and ZERO can couple large steps through C14 from the 9V PLL into the 6V amplifier. Provide a checked current-limiting/clamping interface before U4 pin 3; the functional diagram does not yet specify those protection parts. Use a non-polar C14 because PLL_CTRL can lie on either side of VREF.

### Board 2 Edge Connections

| Net | Direction | Notes |
|---|---|---|
| +6V_REG | in | oscillator supply from Board 1 |
| +9V_PLL | in | CD4046 pin 16; local 100nF and 10uF to pin 8 |
| VREF_3V | in | biases high-pass reset point |
| 0V_A | in | from Board 1 |
| HP_ZERO | out to switch | pole A closes HP node to VREF_3V; separate from ZERO_SW |
| HP_SIG | out | to Board 3 amp input |
| PLL_CTRL_TP | out/test | useful for scope checks |

## Board 3 - Amplifiers, Auto-Zero Integrator and Buffer

Purpose:

```text
HP_SIG -> 10x non-inverting amp -> 10x inverting amp -> buffer -> VDET
             ^                                      |
             +------ slow auto-zero correction <----+
```

This board is the main low-level analogue board. Keep it away from the LED and speaker wiring.

The auto-zero connection below corrects the feedback sign in the earlier draft: feed the inverting integrator output into the **Stage 1 inverting node, U4 pin 2**, not the Stage 2 summing node. This is a schematic correction requiring bench verification, not a reported completed hardware change.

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
  summing node also accepts manual trim
  |
  +-----------------> U5B buffer -> VDET to boards 4 and 5
  |
  v
U5A slow integrator compares Stage 2 output to VREF
  |
  +-- 1M feedback correction into U4A inverting node (pin 2)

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
| U4 pin 2 | Stage 1 inverting node; R11 to VREF, R12 to pin 1, R17 to U5 pin 1 |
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
U4 pin 2 -- 1M --- U5 pin 1 integrator output (R17)
```

The 10x Stage 1 gain is nominal before the servo-injection branch: with the integrator output effectively fixed at signal frequencies, R17 changes the gain to about 10.09. Stage 2 remains -10, giving about -101 overall before servo action.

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
U5 pin 1 -- 1M -- U4 pin 2 Stage 1 inverting node
ZERO pole B shorts U5 pin 1 to U5 pin 2 across C17
```

Feedback sign check: Stage 2 output rising above VREF makes the inverting integrator output fall. Through R17 this raises Stage 1 output, and the inverting Stage 2 then pulls its output back down. The earlier connection to U4 pin 6 instead reinforced the error and could drive the loop to a rail. With R12=90k, R13=10k, R14=100k and R17=1M, the DC correction gain from integrator output to Stage 2 is about +0.9; the ideal servo time constant is about 10/0.9 = 11 seconds. Verify settling and correction range in hardware.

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
| R17 | 1M | integrator output U5 pin 1 to Stage 1 inverting node U4 pin 2 |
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
| INT_RESET_OUT, INT_RESET_SUM | out to switch | isolated pole B across U5 pins 1 and 2 / C17 |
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

First LED threshold = VDB + (VFS - VDB)/10 = about 3.21V.
VDET above about 3.21V starts U7.
VDET below about 2.79V makes VMIRROR exceed about 3.21V and starts U8.
```

RLO/VDB is the bottom of the ten-step divider, not the first LED threshold. Thus these starting values give an approximately +/-0.21V dark region around VREF, subject to comparator tolerances. Recalculate the first threshold whenever VDB or VFS changes.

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

An LM358 is not rail-to-rail. At a 6V supply, VFS=4.20V is near its upper input/output working region; 4.4V must not be assumed valid across variants, temperature and load. Verify the buffered reference while both LM3914 divider strings are connected. Lower the reference and recalibrate the scale or select a suitable amplifier if headroom is insufficient. Apply the same check to U4/U5/U6 outputs; a VREF-centred signal does not imply a symmetric full-rail swing.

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
| 8 | REF ADJ | directly to the same local 0V_PWR node as pin 2; RSET is between pins 7 and 8 |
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

Use each LM3914 pin 2 local ground for its pin 8 connection and local bypass; run that return separately to the Board 1 star. Do not bridge 0V_PWR and 0V_A on Board 4.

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
| BLANK | optional in | reserve only until an LED-supply switch or other verified blanking interface is added; no direct LM3914 blanking pin |

## Board 5 - Audio Output Stage

Purpose:

```text
VDET -> local U11A buffer -> NE555 control voltage -> variable tone -> driver -> speaker/piezo
```

For first tests, a piezo sounder or high-impedance earpiece is kinder to the battery and regulator than an 8 ohm speaker. If using an 8 ohm speaker, keep the driver current pulses off the analogue ground.

### Board 5 Logic Diagram

```text
VDET from Board 3 -> U11A follower -> 100 ohm -> NE555 pin 5 CONTROL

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
| 5 | CONTROL | U11 pin 1 through R25 100 ohm; optional 10nF to 0V_PWR |
| 6 | THRESH | tie to pin 2 |
| 7 | DISCH | RA/RB timing node |
| 8 | VCC | +6V_REG |

Astable timing:

```text
+6V_REG -- RA 1k -- pin 7
pin 7 -- RB 10k pot + 2.2k fixed -- pins 2/6
pins 2/6 -- Ctiming 100nF -- 0V_PWR
VDET -> U11 pin 3; U11 pin 2 tied to pin 1 (voltage follower)
U11 pin 8 -> +6V_REG; U11 pin 4 -> 0V_A
U11 pin 1 -- R25 100 ohm -- NE555 pin 5 CONTROL
pin 5 CONTROL -- 10nF -- 0V_PWR if the tone is jittery
Unused U11B: pin 5 to 0V_A; pin 6 tied to pin 7
```

Use an LM358 for U11 or a compatible buffer checked for the required current and voltage range, with 100nF supply bypass to 0V_A. The NE555 control pin is connected to its internal resistor divider; it is not a high-impedance op-amp input. The earlier direct 10k feed both attenuated pitch control and loaded the shared VDET bus through R18. U11 isolates that load from the display and Board 3. Even the 100 ohm resistor causes a small shift: measure pin 5 rather than assuming it equals VDET. Its capacitor belongs on the timer side of R25. This buffer is a proposed wiring correction, pending bench verification.

With Ctiming=10nF, the nominal uncontrolled astable frequency is about 5.7-26.7kHz across the stated RB range, and driving pin 5 near 3V changes it further. This is not an established comfortable audio range. Start with **100nF for C26** (about 0.57-2.67kHz with uncontrolled pin 5) and set RB by measuring the actual controlled tone.

### Speaker Driver

Low-side NPN driver:

```text
NE555 pin 3 -- 1k -- base of Q2 2N2222
Q2 emitter -------- 0V_PWR
Q2 collector ------ speaker negative
+6V_REG -- R28 100 ohm -- speaker positive (8 ohm speaker)
```

For an inductive speaker, add a diode across the speaker:

```text
diode cathode -> speaker positive (after R28)
diode anode   -> Q2 collector
```

For an 8 ohm magnetic speaker, fit R28 initially as **100 ohm, at least 0.5W**. Direct DC switching of 8 ohm from 6V would demand about 0.75A, beyond this proposed battery/regulator/driver setup. Check Q2 saturation, current and heating before reducing R28. Put the flyback diode directly across the speaker: cathode to speaker positive after R28, anode to Q2 collector. Prefer 1N5819 here. For a passive piezo on this low-side driver, provide a discharge path (for example 100k across the piezo); an active buzzer will not necessarily follow the intended pitch modulation.

### Output Blanking Delay

Blanking should mute outputs without disturbing the PLL or amplifier baseline.

```text
ZERO pole C pressed -> switched +6V on ZERO_SW -> charges Cblank
Cblank discharges through Rblank
BLANK high -> Q3 pulls NE555 RESET low
Optional display blanking requires a separate interface on Board 4
```

Starting circuit:

```text
+6V_REG -- ZERO pole C (N.O.) -- ZERO_SW -- 1k -- D3 -- BLANK
                                              anode -> cathode
BLANK -- Cblank 10uF -- 0V_PWR  (capacitor positive at BLANK)
BLANK -- Rblank 100k -- 0V_PWR
```

D3's anode faces the switched supply and its cathode faces BLANK. Releasing the button disconnects the charging path. Do not wire the diode permanently to +6V: the previous drawing would hold BLANK charged continuously. Board 5 is the only timer owner in this wiring plan.

Use an NPN transistor to pull NE555 pin 4 low while BLANK is high:

```text
BLANK -- 47k -- base Q3
Q3 emitter ---- 0V_PWR
Q3 collector -- NE555 pin 4 RESET
NE555 pin 4 --- 10k --- +6V_REG
```

Timing estimate:

```text
Unloaded RC time constant = 100k x 10uF = 1 second
```

This is not a guaranteed one-second mute. Q3 base current through 47k also discharges Cblank, and release depends on Q3's drive requirement and RESET threshold. Measure the mute duration; use a buffered timer if a defined interval is needed. BLANK is an analogue timing node in this simple circuit, so do not attach a display load directly to it. A Board 4 blanking interface must have negligible input loading or the timer must be buffered.

### Board 5 Components

| Ref | Value / part | Notes |
|---|---|---|
| U9 | NE555 or LM555 | audio astable |
| U11 | LM358 dual | local audio-control follower; unused half wired as above |
| RA | 1k | timing resistor |
| RB | 10k pot + 2.2k fixed | pitch range setting |
| C26 | 100nF starting value | audio timing; replace earlier 10nF and verify pitch under control |
| R25 | 100 ohm | U11 output to pin 5 CONTROL; isolates optional C27 |
| C27 | 10nF | optional pin 5 bypass |
| R26 | 10k | RESET pull-up |
| Q2 | 2N2222 / PN2222 / P2N2222A | speaker driver |
| R27 | 1k | base resistor |
| SPK1 | piezo or 8 ohm speaker | piezo preferred for battery tests |
| D2 | 1N5819 | flyback/clamp directly across magnetic speaker |
| R28 | 100 ohm, >=0.5W | required starting current limit for an 8 ohm speaker |
| Q3 | 2N2222 | blanking reset transistor |
| R29 | 47k | BLANK to Q3 base |
| C28 | 100nF | NE555 supply bypass |
| C29 | 10uF | local +6V bulk |
| C31 | 100nF | U11 supply bypass to 0V_A |
| D3 | 1N4148 | blanking charge diode, cathode toward BLANK |
| R30 | 1k | limits blanking-capacitor charging current |
| Rblank, Cblank | 100k, 10uF | blanking discharge resistor and timing capacitor |

### Board 5 Edge Connections

| Net | Direction | Notes |
|---|---|---|
| +6V_REG | in | NE555 and speaker supply |
| 0V_PWR | in | speaker current return |
| 0V_A | in | U11 signal reference; do not join to 0V_PWR locally |
| VDET | in | from Board 3 |
| BLANK | local/out | Board 5 owns timer; Q3 mutes audio; reserved output to a buffered display interface |
| ZERO_SW | in | switched +6V from isolated front-panel pole C |

## Between-Board Connection Summary

### Board 1 to Board 2

| Net | Purpose |
|---|---|
| +6V_REG | Colpitts oscillator supply as documented; confirm bench oscillator rail |
| +9V_PLL | CD4046 pin 16; separate from +6V_REG |
| VREF_3V | high-pass bias/reset reference |
| 0V_A | oscillator/PLL ground |
| HP_ZERO, VREF_3V | dedicated pole A closes these together; no shared ZERO_SW reset bus |
| PLL_CTRL_TP | optional return test point to front panel |

### Board 2 to Board 3

| Net | Purpose |
|---|---|
| HP_SIG | high-pass filtered PLL signal |
| +6V_REG | amp board supply, if daisy-chained |
| VREF_3V | amplifier reference |
| 0V_A | analogue ground |
| INT_RESET_OUT, INT_RESET_SUM | Board 3 to front-panel pole B only; no connection to Board 2 reset node |

### Board 3 to Board 4

| Net | Purpose |
|---|---|
| VDET | display signal centred on VREF |
| +6V_REG | display supply |
| VREF_3V | display centre/mirror reference |
| 0V_A | signal reference |
| 0V_PWR | LED current return |
| BLANK | from Board 5 only, if a suitable display blanking interface has been added |

### Board 3 to Board 5

| Net | Purpose |
|---|---|
| VDET | audio pitch control voltage |
| +6V_REG | NE555 and driver supply |
| 0V_A | U11 control-buffer signal reference |
| 0V_PWR | audio current return |
| ZERO_SW | front-panel pole C to Board 5 timer, switched +6V |
| BLANK | generated locally on Board 5, not driven by Board 3 |

## Zero Button Wiring

Use one physical ZERO button, but keep the reset functions electrically isolated. A 3-pole normally-open momentary switch is ideal:

| Pole | Action |
|---|---|
| A | A12 HP_ZERO to A2 VREF_3V; shorts Board 2 HP node to reference |
| B | A13 INT_RESET_OUT to A14 INT_RESET_SUM; shorts C17 across U5 pins 1 and 2 |
| C | A1 +6V_REG to A5 ZERO_SW; triggers the Board 5 blanking charge path |

Do not use one single-pole switch to tie the high-pass node and integrator capacitor together. They should reset at the same time mechanically, not become the same electrical node.

ZERO_SW is only pole C's switched supply net. It is not a substitute for poles A and B. Keep the high-impedance integrator reset pair short; if the panel is distant, place isolated relay contacts or a suitable analogue switch beside C17 rather than running its summing node alongside speaker wiring. Electronic reset switching needs its own checked schematic.

Press ZERO only with the coil still and away from metal. Audio blanking hides the audible reset transient; display blanking requires its additional interface. Neither makes a moving or target-present zero calibration meaningful.

## Test Points

Recommended test points on pin headers:

| Test point | Board | Expected signal |
|---|---|---|
| TP1 +6V_REG | 1 | stable +6V |
| TP2 VREF_3V | 1 | stable +3V |
| TP3 OSC_OUT | 2 | about 81kHz small coil / 87kHz large coil |
| TP4 CD4046_VCO_OUT | 2 | square wave from CD4046 pin 4 |
| TP5 PLL_CTRL | 2 | filtered pin 9 voltage after R9; not raw pin 13 |
| TP6 HP_SIG | 2/3 | VREF-centred drift-blocked signal |
| TP7 STAGE1_OUT | 3 | VREF-centred amplified signal |
| TP8 STAGE2_OUT | 3 | VREF-centred inverted amplified signal |
| TP9 VDET | 3/4/5 | buffered detector output |
| TP10 VMIRROR | 4 | mirrored display signal |
| TP11 AUDIO_OUT | 5 | NE555 output square wave |
| TP12 +9V_PLL | 2 | measure between CD4046 pins 16 and 8; bench calibration uses 9V |

## Pinout and Board Wiring Review - 28 November 2026

The L7806 TO-220, CD4046B 16-pin, LM358 8-pin, LM3914 18-pin and NE555 8-pin assignments above were checked against the linked manufacturer datasheets. The transistor pinout remains device/package-specific; no universal E-B-C order is assumed. See also the [TI CD4046B application report](https://www.ti.com/lit/an/scha002a/scha002a.pdf) for pin 10 loading, VCO timing and PC2 waveforms. The following are design-review corrections or remaining bench checks, not proof that all boards have been built and tested.

| Board | Placement and connections to check before soldering |
|---|---|
| 1: power | Put the regulator, bulk capacitors and single ground star near the input. Keep +9V_PLL and +6V_REG on distinct strips/contacts. Route separate analogue, display and audio returns to the star. Check regulation under worst-case load and VREF buffer stability with actual cabling. |
| 2: oscillator/PLL | Put C12 directly between pins 6-7, R7/R8 close to pins 11/12, C15 directly across pins 16-8, and R9/C13 beside pin 9. Keep pin 14/tank wiring short and away from VCO output edges. Keep HP node and reset wiring clean and short. Validate the unspecified oscillator topology and 9V-to-6V transient protection before a strip layout is considered complete. |
| 3: analogue | Keep feedback resistors at their op-amp pins. R17 must go to U4 pin 2 for negative auto-zero feedback. Keep integrator pin 2, C17 and its reset contacts close together; leakage and contamination matter with 1M resistors. Check Stage 1 offset/headroom with the high-pass source impedance and verify that ZERO releases into stable settling. |
| 4: display | Keep LED/LM3914 current on 0V_PWR; U6/U10 use 0V_A. Join these only at Board 1. Buffer RLO/RHI and check their loaded voltages and LM358 headroom. RLO is not the first LED threshold. BLANK needs a separately designed display interface. |
| 5: audio | Keep U11 and its 0V_A signal path away from U9/Q2 and the speaker loop on 0V_PWR. Use the local control buffer, speaker current limiter and switched blanking charge path. Do not bridge the two ground returns on this board. Measure actual pitch and mute duration. |

### Commissioning Checks

1. With power off, check for strip bridges and verify every supply/ground contact, IC orientation and unused-input termination. Confirm no continuity between +9V_PLL and +6V_REG, and no unintended local 0V_A/0V_PWR bond with the star disconnected.
2. Power Board 1 alone, then Board 2. Check both supply rails, VREF and oscillator input amplitude. Record R7/R8, fitted C12, actual standalone VCO endpoints and the measured 9kHz lock range for this build.
3. Test both coils separately. Record no-target frequency, pin 9 voltage, lower/upper frequency margins, warm-up drift and target response. The illustrative 79.5-88.5kHz range must not be entered as a measured result without testing.
4. Add Board 3 with display/audio disconnected. Confirm HP_SIG resets to 3V, both gain stages remain in range, and the corrected auto-zero loop recentres a small error rather than reinforcing it. Test coil changes/startup only with the input protection in place.
5. Add Board 4, then Board 5. Check that their load pulses do not disturb lock or VREF; verify display thresholds, current, pitch, ZERO isolation and blank release. Recheck loop settling after timing-resistor changes.

## Build Notes

- Keep Board 2 physically away from Board 4 and Board 5.
- Run LED and speaker currents through 0V_PWR, not through the oscillator/amp ground return.
- Use a single 0V star point on Board 1.
- Decouple every IC locally with 100nF close to its supply pins.
- If using bar mode on both LM3914s, choose low LED current first. Dot mode is much better for battery life.
- Label display polarity only after measurement. Because the amplifier chain includes an inverting Stage 2, the final VDET polarity may be opposite to the raw PLL control-voltage movement.
- Before connecting the display/audio boards, prove Board 2 and Board 3 on the oscilloscope: oscillator frequency, CD4046 lock, PLL_CTRL movement, HP_SIG reset, and VDET centred near VREF.
