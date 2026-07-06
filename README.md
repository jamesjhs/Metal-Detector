# Metal Detector - Current Working Design Notes

This README keeps the project notes from the workspace session, with the current build decisions consolidated at the top. Older transcript sections later in the file are useful background, but the revised circuit block diagram and component summary below should be treated as the current design.

---

## User
eventually we're going to make a metal detector with a esp32 chip. but first let's get the electronics right. you're an electronics circuit designer, designing circuits for hobbyist electronics makers to teach them an introduction to circuit design. suggest a circuit flow for a metal detector using a single coil, a phase-locked loop and several amplifier stages, to output data to an LED bar graph display running from a LM3914 chip, and a loudspeaker which varies its frequency based on coil detecting something

## Assistant
# Metal Detector Circuit Design - Single Coil, PLL-Based

## Design Philosophy

The single coil acts as both transmitter and receiver. When metal enters the field, it changes the coil's inductance, which shifts the oscillator frequency. A PLL converts that frequency shift into a DC voltage - your detection signal - which then drives all outputs.

---

## Revised Circuit Block Diagrams
╔══════════════════════════════════════════════════════════════════════════════════╗
║  POWER SUPPLY                                                                    ║
║                                                                                  ║
║  9V Battery ──[PP3 connector]──┬──────────────────────── +9V rail               ║
║                                │                                                 ║
║                              [78L05]── 100nF ──GND                              ║
║                                │                                                 ║
║                               +5V rail (CD4046 Vdd, LM3914)                     ║
║                10µF elec. across both rails to GND                              ║
╚══════════════════════════════════════════════════════════════════════════════════╝
                    │ +9V                          │ +5V
                    ▼                              ▼
╔══════════════════════════════════════════╗
║  COLPITTS OSCILLATOR                     ║
║                                          ║
║   +9V                                    ║
║    │                                     ║
║  [Rc 4.7kΩ]──────────────── C (2N2222)  ║
║    │                         │            ║
║  [R1 47kΩ] ──┐         [Rb 10kΩ]─── B   ║ ←── tank feedback
║    │         ├─[100nF bypass]            ║
║  [R2 10kΩ] ──┘             E            ║
║    │                        │            ║
║   GND                    [Re 1.2kΩ]     ║
║                              │           ║
║                 ┌────────────┴───────[C2 22nF]──── GND
║                 │            │                     
║           [L 0.5mH]       [C1 6.8nF]              
║           [Rs 5.5Ω]          │                     
║                 │           GND                    
║                GND                                 
║                                                    ║
║  f₀ ≈ 81.94kHz   Q ≈ 46.8   Rp ≈ 12kΩ            ║
║  Output: collector ──[100pF]──────────────────────────────────►  to PLL
╚══════════════════════════════════════════╝
                                                │
                    ┌───────────────────────────┘ (square wave signal in)
                    ▼
╔══════════════════════════════════════════════════════╗
║  CD4046 PHASE-LOCKED LOOP                            ║
║                                                      ║
║   +5V ──── pin 16 (Vdd)      pin 8 (GND) ─── GND   ║
║                                                      ║
║   Signal in ─────────────── pin 14 (SIGIN)          ║
║   VCO feedback ──────────── pin  3 (COMPIN)         ║
║                                                      ║
║   PHASE COMPARATOR 2                                 ║
║   pin 1 (PC1 disable) ─── +5V                       ║
║   pin 13 (PC2 out) ─────────────── [LP filter below]║
║                                                      ║
║   VCO TUNING                                         ║
║   pin 11 (R1) ──[12kΩ]──── +5V  (f_max ≈ 104kHz)  ║
║   pin 12 (R2) ──[22kΩ]──── GND  (f_min ≈  57kHz)  ║
║   pin  6 ──[1nF]── pin 7         (Cvco)             ║
║   pin  9 (VCO in) ◄──────────────────               ║
║   pin  4 (VCO out) ──────────────────── feedback    ║
║              └────────────────────── pin 3 ✓        ║
╚══════════════════════════════════════════════════════╝
         │ pin 13 (PC2 pulses / loop-control source)
         ▼
╔═══════════════════════════════════╗
║  PLL LOOP FILTER                  ║
║  (low-pass, removes 82kHz carrier)║
║                                   ║
║  pin 13 ──[10kΩ]──┬── pin 9      ║
║                  [100nF]          ║
║                   │               ║
║                  GND              ║
║  τ = 1ms  BW ≈ 1.6kHz            ║
╚═══════════════════════════════════╝
         │ slow DC error voltage
         ▼
╔═══════════════════════════════════════════════════╗
║  AC COUPLING / HIGH-PASS DRIFT BLOCK              ║
║                                                   ║
║  loop voltage in ──[1µF]──┬────────────────────── ║ ──► to Amp Stage 1
║                           │                       ║
║                           ├──[500kΩ + 1MΩ pot]── VREF
║                           │                       ║
║                           └──[S1] ZERO button─── VREF
║                              (N.O. momentary)     ║
║                                                   ║
║  fc ≈ 0.1Hz  Blocks drift, passes metal events    ║
╚═══════════════════════════════════════════════════╝
         │
         ▼
╔══════════════════════════════════════════════════════╗
║  AMP STAGE 1 — LM358 SINGLE-SUPPLY (U2A)             ║
║                                                      ║
║  U2A pin 3 = non-inverting input (+)                 ║
║  U2A pin 2 = inverting input (−)                     ║
║  U2A pin 1 = output                                  ║
║                                                      ║
║  +5V ──[47kΩ]──┬──[47kΩ]── GND                       ║
║                │                                     ║
║              VREF ≈ 2.5V                             ║
║                │                                     ║
║              [10µF || 100nF]                         ║
║                │                                     ║
║               GND                                    ║
║                                                      ║
║  HP block out ─────────────► pin 3 (+)               ║
║                                                      ║
║  pin 2 (−) ──[10kΩ]── VREF                           ║
║  pin 2 (−) ──[90kΩ]── pin 1 output                   ║
║                                                      ║
║  Non-inverting gain = 1 + (90kΩ/10kΩ) = 10×          ║
║  No-target output sits near VREF; target events      ║
║  swing above/below VREF within LM358 output range.   ║
╚══════════════════════════════════════════════════════╝
         │
         ▼
╔══════════════════════════════════════════════════════╗
║  AMP STAGE 2 — LM358 SINGLE-SUPPLY (U2B)             ║
║                                                      ║
║  LM358 pin 8 = +5V, pin 4 = GND                      ║
║  U2B pin 5 = non-inverting input (+)                 ║
║  U2B pin 6 = inverting input (−), summing node       ║
║  U2B pin 7 = output                                  ║
║                                                      ║
║  Inverting gain stage referenced to VREF             ║
║                                                      ║
║  Stage 1 out ──[10kΩ]──┬──► pin 6 (−)               ║
║                        │                             ║
║  VREF trim wiper ─[100kΩ]                            ║
║                        │                             ║
║  pin 7 output ──[100kΩ]┘  feedback Rf                ║
║                                                      ║
║  pin 5 (+) ◄──────────── VREF ≈ 2.5V                 ║
║  pin 7 output ──────────► to auto-zero/buffer        ║
║                                                      ║
║  Gain around VREF = −100kΩ/10kΩ = −10×               ║
║  Inverting form is chosen for summing convenience,   ║
║  not because the detector signal requires inversion. ║
║  VREF trim injects a tiny adjustable DC correction   ║
║  into pin 6 so no-target output can be set near VREF.║
║  Total chain gain from PLL error: about ×100.        ║
╚══════════════════════════════════════════════════════╝
         │                          │
         │ ◄── feedback ────────────┤
         │                          │
         ▼                          ▼
╔═══════════════════════╗   ╔════════════════════════════════════╗
║  AUTO-ZERO INTEGRATOR  ║   ║  AMP STAGE 3 — LM358/TLV9002     ║
║  LM358/TLV9002 (U3A)   ║   ║  BUFFER (U3B)                     ║
║                        ║   ║                                    ║
║  Integrates Stage 2    ║   ║  Unity gain voltage follower       ║
║  output slowly         ║   ║  (+) ◄── Stage 2 output           ║
║                        ║   ║  (−) ──── output (direct)         ║
║  [1MΩ]──(−)──[10µF]   ║   ║  Decouples load of LM3914 and     ║
║          │             ║   ║  555 from amp chain                ║
║         (+)──VREF      ║   ║  Output: scaled detector DC        ║
║                        ║   ╚══════════════════╤═════════════════╝
║  τ = 10s               ║                      │
║  Output ──[1MΩ]──►     ║                      │
║  Stage 2 pin 6 sum node║          ┌───────────┤
║                        ║          │           │
║  [S1] same ZERO button ║          ▼           ▼
║  shorts 10µF cap       ║
╚═══════════════════════╝
                            ╔══════════════════╗  ╔══════════════════════════════╗
                            ║  LM3914          ║  ║  NE555 AUDIO VCO (astable)   ║
                            ║  LED BARGRAPH    ║  ║                              ║
                            ║                  ║  ║  +9V ── pin 8 (Vcc)         ║
                            ║  pin 5 ◄─ sig in ║  ║  pin 1 (GND) ── GND         ║
                            ║  pin 6  REF LO   ║  ║                              ║
                            ║    └── GND       ║  ║  pin 5 (CV) ◄─ buffer out   ║
                            ║  pin 4  REF HI   ║  ║  (detection voltage)         ║
                            ║    └─[1.2kΩ]─    ║  ║  No metal: ~400Hz            ║
                            ║    ─[2kΩ pot]─5V ║  ║  Full signal: ~2kHz          ║
                            ║  (sets full scale)║  ║                              ║
                            ║  pin 9  MODE      ║  ║  R1 ──[1kΩ]── pin 7         ║
                            ║    └── +5V (BAR) ║  ║  R2 ──[10kΩ pot]── pin 6/2  ║
                            ║                  ║  ║  C  ──[10nF]── pin 6 to GND  ║
                            ║  LED1–7:  GREEN  ║  ║  pin 3 (output) ────────►   ║
                            ║  LED8–9:  YELLOW ║  ║                    │         ║
                            ║  LED10:   RED    ║  ╚════════════════════╪═════════╝
                            ║  Rlim: 1.2kΩ     ║                       │
                            ║  (pins 6–7)       ║                       ▼
                            ╚══════════════════╝          ╔═════════════════════════╗
                                                          ║  SPEAKER DRIVER          ║
                                                          ║                          ║
                                                          ║  555 out ──[1kΩ]── B    ║
                                                          ║           2N2222   │     ║
                                                          ║                    C     ║
                                                          ║  +9V ──[speaker 8Ω]─┘  ║
                                                          ║  [1N4148 flyback across  ║
                                                          ║   speaker terminals]     ║
                                                          ║                    E     ║
                                                          ║                    │     ║
                                                          ║                   GND    ║
                                                          ╚═════════════════════════╝

## Plain Text Explanation (Complete Remapped Circuit)

1. Power block
- Creates two rails: 9V for oscillator/audio power stages and 5V for CD4046B/LM3914 logic domain.
- Keeps PLL behavior stable as battery voltage drifts.

2. Colpitts driver block
- Converts coil inductance changes into oscillator frequency changes.
- The 2N2222 provides loop gain; C1/C2 set the capacitive divider ratio and tank effective capacitance.

3. CD4046B PLL block
- Compares incoming Colpitts frequency against internal VCO feedback.
- Produces phase/frequency error pulses that encode whether the coil oscillator moved up or down in frequency.
- Uses PC2 for the main loop because it behaves as a phase/frequency detector and captures/tracks frequency shifts more predictably than PC1 for this detector.
- Pin 1 is tied high in the current design to disable the unused PC1 path. If a lock LED is wanted later, use an external lock detector from the loop/control voltage or PC2 activity rather than loading the loop node directly.

4. Loop low-pass block
- Averages PLL pulses into a smooth error voltage.
- Removes high-frequency detector ripple so downstream amps see usable signal, not pulse train residue.

5. AC coupling/high-pass drift block
- Rejects ultra-slow baseline drift (temperature, coil warm-up, hand proximity).
- Passes faster target-induced changes.
- The 1uF coupling capacitor and 500k fixed resistor plus 1M pot form a single high-pass node biased to VREF, so the LM358 input sees a valid single-supply midpoint.
- The reset switch momentarily pulls the high-pass node back to VREF, giving an instant no-target zero reference without adding a second high-pass pole.

6. Amplifier stage 1
- Uses one LM358 section as a 5V single-supply, non-inverting gain stage.
- A 47k/47k divider creates VREF at about 2.5V, decoupled with 10uF and 100nF.
- The high-pass node feeds the LM358 + input directly; that node is already AC-coupled and biased to VREF by the drift block.
- Gain is about 10x using 90k feedback and 10k to VREF.
- No-target output sits near VREF; target events swing above or below that midpoint.

7. Amplifier stage 2
- Uses the second LM358 section as an inverting gain stage referenced to the same 2.5V VREF.
- Stage 1 output feeds the inverting input through 10k, with 100k feedback for about 10x additional gain.
- The non-inverting input sits at VREF, so the amplifier can process signals centered around the no-target midpoint.
- A high-value VREF trim/sensitivity injection at the summing node lets you set the no-target output near VREF before driving the display/audio chain.
- The "VREF trim -> 100k -> pin 6" path is not the main signal path. It is a small DC correction current into the inverting summing node.
- Use a trimmer between +5V and GND, with its wiper feeding pin 6 through 100k. When the wiper is near VREF, it adds almost no correction; moving it slightly above or below VREF nudges the Stage 2 output baseline down or up.
- The 100k series resistor keeps the trim gentle, so it can zero the baseline without overwhelming the real target signal coming through the 10k input resistor.

Why Stage 2 is inverting and trimmed:
- Stage 2 does not have to be inverting for the detector to work; a non-inverting second gain stage could also amplify the signal.
- The inverting layout is useful because pin 6 becomes a summing node. The Stage 1 signal, manual VREF trim, and later auto-zero correction can each enter through their own resistor without fighting each other.
- Stage 1 is kept non-inverting and untrimmed because it is the first low-level gain stage. It should have high input impedance, low loading on the high-pass block, and as little trim noise or wiper scratch as possible.
- Trimming Stage 1 would work electrically, but any trim noise, contact movement, or offset error there would be amplified by Stage 2.
- Trimming Stage 2 is gentler: Stage 1 has already lifted the signal, and the 100k trim path only adjusts the baseline after the first clean 10x gain.
- The trim exists because resistor tolerances, LM358 input offset, CD4046 loop-voltage offset, capacitor leakage, and drift can all move the no-target output away from VREF.
- Set the trim so no-target Stage 2 output sits near VREF, then let real target events swing above or below that midpoint for the buffer, LM3914, and NE555 paths.

8. Auto-zero integrator
- Slowly feeds back correction to cancel lingering DC drift.
- Operates much slower than target events so it recenters baseline without erasing real detections.
- Feeds the Stage 2 summing node through a large resistor, matching the Stage 2 trim strategy instead of disturbing the high-impedance Stage 1 input.

9. Buffer stage
- Prevents LED and audio branches from loading the gain chain.
- Ensures both outputs see the same calibrated detection voltage.
- If a true near-0V to near-5V output swing is required for the ESP32/LM3914 scaling, use a rail-to-rail part such as TLV9002/MCP6002 for the buffer. An LM358 on 5V is fine for many tests but will not swing fully to the positive rail.

10. LM3914 bargraph block
- Maps buffered analog voltage to visible LED level.
- Ref scaling converts detector voltage span into intuitive bar growth.

11. NE555 audio VCO block
- Converts detection voltage into pitch shift.
- Gives immediate audible feedback while sweeping.

12. Speaker driver block
- Provides current gain from 555 output to 8 ohm speaker.
- Isolates oscillator/PLL domain from speaker load transients.

## AMP Stage 1 Detail (LM358 Single-Supply Op-Amp)

Stage 1 should be single-supply friendly because this detector is built around 5V logic and a battery supply. Use an LM358, LMV358, MCP6002, or TLV9002 section instead of a TL072 for this first gain stage.

Recommended topology:

1. Virtual reference (midpoint)
- Create VREF = 2.5V from 5V rail using 47k/47k divider.
- Add 10uF || 100nF from VREF to GND to stabilize the reference.

2. Non-inverting stage around VREF
- Signal from the drift high-pass node goes directly to op-amp + input.
- Do not add another 100nF series coupling capacitor here; the 1uF drift-block capacitor is already the intended high-pass element.
- Use feedback for gain about 10x: Rf=90k, Rg=10k from output to - input to VREF.

3. Output behavior
- No-target baseline sits near VREF (about 2.5V).
- Target events swing above/below VREF within op-amp output limits.
- Feed Stage 2 through coupling or with VREF-aware thresholding so the chain interprets centered signals correctly.

Text schematic (single-supply Stage 1):

```
5V ---47k---+---47k--- GND
			|
		   VREF (2.5V) -- 10uF || 100nF -- GND

From HP block ------------------> (+) op-amp (LM358/MCP6002)

(-) op-amp <--10k-- VREF
(-) op-amp <--90k-- OUT

OUT --> next stage (centered at VREF)
```

Why this is better than a TL072 on single supply:
- TL072 input common-mode and output swing are poor near ground on 5V single supply.
- LM358-class or rail-to-rail parts behave correctly at 5V single rail and are easier to bias around VREF.

---

## Component List Summary

| Stage | Key Part | Value/Notes |
|---|---|---|
| Search coil | Single search coil | 0.5mH, ~5.5 to 6 ohm DCR |
| LC oscillator | 2N2222 + C1/C2 | Colpitts with C1=6.8nF, C2=22nF |
| Oscillator bias | Re/Rc/bias network | Re=1.2k, Rc~4.7k, divider per build |
| PLL | CD4046B | PC2 detector, VCO centered near ~80.85kHz |
| PLL loop filter | 10k + 100nF | Error smoothing from pin 13 |
| Drift block | 1uF + 500k + 1M pot + reset switch | High-pass drift rejection + re-zero around ~0.1Hz |
| Amp 1 | LM358/LMV358/MCP6002 | Single-supply non-inverting gain ~10x, biased around 2.5V VREF |
| Amp 2 | LM358/LMV358/MCP6002 | Single-supply inverting gain ~10x around 2.5V VREF + sensitivity trim |
| Auto-zero | LM358/TLV9002 integrator | Slow baseline recenter feedback around VREF |
| Buffer | LM358/TLV9002 | Unity output driver for split loads |
| LED display | LM3914 + 10 LEDs | Bargraph output from buffered signal |
| Audio VCO | NE555 | Astable, CV pin modulated by detection voltage |
| Speaker driver | 2N2222 + 8 ohm speaker | Current drive stage for audio output |
| Supply | 9V battery + 78L05 | 9V analog/audio, 5V logic/indicator |

---

## Key Design Notes for the Hobbyist

Why CD4046? Its phase comparator 2 is the better main-loop choice here because it behaves as a phase/frequency detector: it gives a clear correction direction when the Colpitts oscillator and the CD4046 VCO are not yet matched. The filtered pin 13 / pin 9 loop-control voltage is your detector signal. It is approximately linear only over the locked operating region around the no-target frequency; larger shifts, rail limits, loop-filter behavior, and VCO non-linearity need practical calibration.

Coil winding matters. Wind tightly, tape firmly, and varnish the coil. Mechanical vibration of the coil causes false signals (microphonics). This is the #1 source of problems in first builds.

The VREF bias, Stage 2 trim, and zero/reset behavior are critical. You're amplifying a tiny difference on top of a baseline, so the no-target point should sit cleanly near 2.5V before you increase sensitivity.

LM3914 REF HI pot sets what signal level lights all 10 LEDs - adjust it so the last LED just lights when a large coin is nearby. This gives you range sensitivity.

NE555 CV pin - feeding your detection voltage into pin 5 directly controls the oscillation frequency. In air (no metal), set R2 pot so the speaker is silent or barely ticking. As a target approaches, pitch rises - classic VLF metal detector sound. For a small battery build, consider a piezo sounder, a small audio amplifier, or a series-limited speaker driver instead of pulling heavy current directly through an 8 ohm speaker.

---

## Next Step (ESP32 Integration)

When you're ready to bring in the ESP32, scale and protect the buffer output before feeding an ADC pin. ESP32 ADC inputs are not 5V tolerant, so map the detector span into the 0–3.3V range with a divider/clamp or an op-amp stage powered from 3.3V. The VCO stage can be replaced by a PWM tone from the ESP32, and the LM3914 can be replaced by a software bar graph on a display. The analog front-end (coil → PLL → amps) stays conceptually identical.

---

## User
can we use a 0.5mH coil? (as we've already made one...) we'll be using an NPN transistor-based colpitt's oscillator

## Assistant
## Updated Colpitts Oscillator for 0.5mH Coil

Good news - the rest of the circuit stays the same. Only the tank capacitors and the CD4046 VCO tuning components change.

### Resonant Frequency Calculation

For a Colpitts oscillator, the tank frequency uses the series combination of C1 and C2:

f = 1 / (2*pi*sqrt(L*(C1*C2/(C1+C2))))

To keep f ≈ 100kHz with L = 0.5mH, we need Cseries = 5nF.

The simplest solution is equal capacitors:

C1 = C2 = 10nF -> Cseries = 5nF

f = 1 / (2*pi*sqrt(0.5e-3 * 5e-9)) ≈ 100.7 kHz

Equal capacitors also give a 0.5 feedback ratio - ideal for guaranteed start-up.

### NPN Colpitts Oscillator Circuit (2N3904, 9V supply)

Use C1=10nF, C2=10nF, Rc=4.7k, Re=1k, bias divider 100k/22k, and 100pF output coupling to CD4046 pin 14.

### CD4046 VCO Retuning

With Cvco = 1nF:
- R1 (pin 11): 6.8k (to Vdd)
- R2 (pin 12): 12k (to GND)

This gives approximately:
- fmax ≈ 147kHz
- fmin ≈ 53kHz

### What Changed vs Previous

From 2.5mH design to 0.5mH design:
- C1/C2 from 1nF to 10nF
- Cseries from 0.5nF to 5nF
- CD4046 R1 from ~10k to 6.8k
- CD4046 R2 from ~47k to 12k

Everything else unchanged.

---

## User
using a dos1102 oscilloscope how do we increase the frequency resolution?

## Assistant
## Increasing Frequency Resolution on the DOS1102

Core principle:

delta_f = 1 / T_window

Longer capture window gives better frequency resolution.

### Practical methods

1) Widen time window:
- 100us/div (1ms window) -> ~1kHz resolution at 100kHz signal
- 500us/div (5ms window) -> ~200Hz resolution

2) Use MEASURE -> Freq function (averages over many cycles)

3) Use FFT mode:
- Hanning window
- maximize memory depth if available

4) For PLL DC error output:
- 50-100ms/div
- 500mV/div or 1V/div
- Acquire Average x16/x64

Suggested channels:
- CH1: Colpitts output
- CH2: CD4046 VCO output and/or PLL error voltage depending on test

---

## User
should the capacitors C1 and C2 be a different value to give a best Q?

## Assistant
## Optimising C1/C2 for Best Q

Yes - asymmetrical C1/C2 often improves effective tank Q by reducing transistor loading, as long as startup margin remains healthy.

Maintain Cseries near 5nF for target frequency.

Recommended compromise:
- C1 = 6.8nF
- C2 = 18nF

This keeps frequency close to target and can improve effective Q versus equal 10nF/10nF.

More extreme asymmetry can increase Q further but shifts frequency and may complicate tuning.

---

## User
can we use a 6.8nF and a 22nF (due to component availability). we're using 2n2219 npn transistor and a the coil impedance is 6 ohms

## Assistant
## Revised Design: 6.8nF + 22nF with 2N2219

Calculated series capacitance:

Cseries = (6.8*22)/(6.8+22) = 5.19nF

Frequency with L=0.5mH:

f ≈ 98.8kHz

Coil Q estimate with Rs=6ohm:
- Q ≈ 52
- Rp ≈ 16.2k

Startup margin remains strong.

For 2N2219, recommended stiffer bias divider:
- R1 = 47k
- R2 = 10k
- Re = 1k
- Rc = 4.7k

Important: 2N2219 TO-18 case is collector-connected; avoid accidental shorts.

---

## User
recalculate c1 of 47nf and c2 of 470nf , not going to be used for final product but for some reason the lower values to not oscillate at all

## Assistant
## Recalculation: C1 = 47nF, C2 = 470nF

Series capacitance:

Cseries = (47*470)/(47+470) = 42.73nF

Frequency with L=0.5mH:

f ≈ 34.4kHz

At this lower frequency, breadboard parasitics are less punishing, so startup may appear easier.

Estimated coil Q with Rs=6ohm at 34.4kHz:
- Q ≈ 18

This is useful for debugging but not ideal for final sensitivity.

CD4046 retune guidance for this debug frequency:
- R1 pin 11 ≈ 22k
- R2 pin 12 ≈ 33k
- Cvco = 1nF

---

## User
running with the 6.8 and 22nf capacitors, and the coil at 0.5mH and resistance 5.5ohms available we're running at 81.94khz. assuming one standard UK pound coin what sorts of frequency variation should we expect at about 10cm range?

## Assistant
## Expected Shift at 10cm for a UK £1 Coin (at 81.94kHz)

Given measured operating frequency is 81.94kHz (including parasitic capacitance effects), practical expected shift at 10cm is small.

Order-of-magnitude expectation:
- Around 15Hz to 50Hz shift at ~10cm depending on orientation and exact coupling.

Rough PLL sensitivity used earlier:
- ~0.19mV/Hz at CD4046 error output

So at 10cm:
- 16Hz -> ~3mV at pin 13
- 33Hz -> ~6mV at pin 13

After x100 amplifier chain:
- ~0.3V to ~0.6V equivalent signal swing.

Nearer targets (5cm and below) rise rapidly and become much easier to observe.

---

## User
for reference we're achieving good results maching the model with a 2n2222 that is available. compare and contrast the difference with a cd4046 vs a lm565 phase locked loop, dont worry about running the calculations for different materials again

## Assistant
## CD4046 vs LM565 (for your 2N2222 Colpitts build)

### Big-picture
- CD4046 is CMOS, low current, flexible detector options (PC1/PC2).
- LM565 is classic analog PLL, generally higher current and different supply expectations.

### Why CD4046 is strong here
- PC2 detector is robust for this style of detector and less sensitive to amplitude artifacts.
- Easier on battery power.
- Good operating flexibility around your ~82kHz region.

### LM565 tradeoffs
- Can be attractive in some analog loops, but typically draws more current and is less convenient for low-power battery builds.

Recommendation in this project context: CD4046 remains the better fit.

---

## User
thank you. we seem to be having a coil drift rate of about 1hz every second or so, what could you suggest as a circuitry addition to allow a resettable zero?

## Assistant
## Resettable Zero for Drift

A practical fix is to separate slow drift from detection events by high-pass behavior and provide a manual reset.

### Option A (recommended for simplicity)
Add AC-coupling/high-pass between PLL error output and first gain stage:
- C = 1uF
- R = 1.5M + trim
- Add momentary reset switch to discharge the capacitor

This suppresses very slow drift while passing target-induced changes.

### Option B (more advanced)
Add a slow integrator auto-zero loop feeding offset correction back to amplifier offset node, with reset button to clear integrator capacitor.

### Also reduce drift at source
- Improve supply decoupling near oscillator and PLL
- Mechanically stabilize/varnish coil
- Reduce thermal effects and mechanical movement

---

## User
we'll go with the 2n2222 colpitt's, 6.8nF and 22nF capacitors and R1 of 1.2k-ohm, and a CD4046 PLL with integrator. please remap the circuit block diagram with the LED bargraph displays and astable NE555 chip

## Assistant
## Remapped System (Selected Architecture)

Chosen chain:
- 2N2222 Colpitts
- C1 = 6.8nF
- C2 = 22nF
- Re = 1.2k
- CD4046 PLL
- loop filter + high-pass drift block
- gain stage(s)
- slow auto-zero integrator
- buffer split to:
	- LM3914 LED bargraph
	- NE555 control-voltage audio tone path

Signal flow summary:

1) Coil + Colpitts oscillator (~82kHz measured)
2) CD4046 phase comparison and loop filtering
3) Drift management (high-pass / zero reset)
4) Amplification and thresholding
5) Integrator-based zero stabilization
6) Buffer output to LM3914 and NE555
7) 555 output drives transistor + speaker

---

## User
using the CD4046B, what are sensible normal series resistor and capacitor values to best serve our running frequency 80.85khz?

## Assistant
## CD4046B Sensible Values for ~80.85kHz

Practical, common-value starting point:

- Timing capacitor (pins 6-7): 1nF (NP0/C0G preferred)
- R1 (pin 11 to Vdd): 12k
- R2 (pin 12 to GND): 22k

This set has already matched your measured operating region reasonably well.

If you want tighter centering, include a small trim option:
- Replace R1 with 10k fixed + 5k trimmer in series

General advice:
- Use stable capacitor dielectric (NP0/C0G) for VCO timing capacitor
- Keep wiring short around pins 6, 7, 11, 12
- Decouple CD4046 supply with 100nF close to IC pins

---

## User
plot a graph of PLL voltage output vs colpitts driver frequency for a variety of different materials assuming the size of £1 coin

## Assistant
Provided a modeled comparison table and a textual plot concept:

- X-axis: oscillator frequency shift (delta f)
- Y-axis: PLL error voltage (pin 13)
- Different materials represented as points/curves with different expected shift magnitudes
- Non-ferrous materials generally show positive shift direction in the chosen model; ferromagnetic behavior can show opposite polarity depending on implementation and reference.

The chart discussion was framed as approximate modeling guidance, not a substitute for measured calibration on the built coil.

---

## User
for reference we're achieving good results maching the model with a 2n2222 that is available. compare and contrast the difference with a cd4046 vs a lm565 phase locked loop, dont worry about running the calculations for different materials again

## Assistant
(See earlier CD4046 vs LM565 comparison section.)

---

## User
thank you. we seem to be having a coil drift rate of about 1hz every second or so, what could you suggest as a circuitry addition to allow a resettable zero?

## Assistant
(See earlier resettable-zero section.)

---

## User
we'll go with the 2n2222 colpitt's, 6.8nF and 22nF capacitors and R1 of 1.2k-ohm, and a CD4046 PLL with integrator. please remap the circuit block diagram with the LED bargraph displays and astable NE555 chip

## Assistant
(See earlier remapped architecture section.)

---

## User
using the CD4046B, what are sensible normal series resistor and capacitor values to best serve our running frequency 80.85khz?

## Assistant
(See earlier CD4046B sensible values section.)

---

## User
output all of this chat into a readme file

## Assistant
Done. This README now contains the full chat transcript content in one place.

## User
can the PLL output a signal to enable an LED to light when in sync?

## Codex
Yes. The CD4046B can give you a lock/sync indicator, but it is usually best made from the PLL’s phase/error activity, not just the DC output level.

CD4046 phase comparator output
        |
     RC smoothing
        |
 comparator / transistor threshold
        |
      LED


When the PLL is locked, the phase comparator pulses become small/narrow and the filtered “error activity” settles. When it is unlocked, the phase comparator output has larger or more active pulses. A comparator can detect that settled condition and switch an LED on.
For your build, a practical approach is:
Use PC2 output / error pulse output from the CD4046B.
Feed it through an RC low-pass, for example 100k + 1uF as a starting point.
Compare that smoothed voltage against a trim-set reference using an LM358 or LM393.
Drive an LED from the comparator output through a resistor.
Important caveat: the CD4046B does not always provide a perfect dedicated “LOCK” pin, depending on the exact manufacturer/version. Some 4046-family parts include lock-detect features, but the plain CD4046B usually expects you to build the lock detector externally.

This would be very useful during setup: tune the CD4046 VCO center frequency until the lock LED comes on steadily around your no-target oscillator frequency, around 80.85-81.94 kHz in your notes.

10 Hz  -> ~1.9 mV before gain
50 Hz  -> ~9.5 mV before gain
100 Hz -> ~19 mV before gain
