Log entry			
14-Aug	Filters in place after BFO working as expected, 3khz difference and PLL set to 3khz gives predictable output		
    Next time: Swap coil in for one of the signal generators		
    Consider decreasing sensitivity of pots. 		
            
13-Sep	Used sig gen to determine at 71khz base the voltage change with frequency. 		
    Next time: Make subtracting op-amp to look into the decimal millivolt range		
            
27-Sep	Used 741 to make unity difference amp, discovered voltage fluctuation is of the region of ~0.2mV through sig gen and 1Meg v.div		
    Next time: Use auto-zeroing op-amp. And connect coil to determine wander		
            
29-Sep	Found that 4046 signal output is less than its noise output, lots of AC noise and wandering baseline		
    Next time: Use 565 to replicate board, determine output from Diff Amp + Active low-pass filter, and consider DC removal		
            
03-Oct	Rebuilt 565 circuit, 30mV difference with SMA tin; problem with Subtraction Amp seemingly has x0.1 gain		
    Next time: Fix Sub Amp; consider unity gain follower? Experiment with notch filters using OpAmp		
            
05-Oct	Lesson 1: power supply smoothing; subtractor now works. Included RC filters on signal lines, but now unsure of optimum values of R/C		
    Next time: see what output from Board 1 looks like and if it would benefit from filtering at earlier stages		
            
12-Oct	Switched high surface area cap with lower, more thermal stability.  		
            
20-Nov	Re-switching to polyester caps - changed low pass filter cap		
    Next time: Caps to change: PLL9 4.7nF, PLL7 10nF; Colpitts 1 & 2		
            
23-Jan	12.55khz Colpitts; 12.9khz PLL FRFreq		
    Changed far right cap.		
    Gold ring and 50p at 5 cm depth		
    Next time: make new coil/try with other coil		
            
25-Jan	Checked and tuned coils - both work within capture range of PLL; small coil more sensitive to gold at 11.62kHz		
    Next time: mount the coils		
            
25-Nov	Unstable flip signal still occurs; all chips now have caps, no point checking V_CC for fluctuations		
    Next time: build each individual portion of the circuit again		
    Have a look at original circuit with long-tailed pair 		
            
25-Jul	Power supply is stable to 0.001v		
    Outputs on 6 and 7 stable, separated by 100mv at lock		
    Free-running frequency: 12.4khz; Coil at 11.26khz and locked		
    Next time: measure input voltages to the bargraph display, run without bargraph display to determine stability		
            
31-Jul	LM565 on breadboard, with constant voltage supply, some drift VCO frequency over time		
    V6-7 comparison below with time		
    t	d_v	base 
    22:59	-23.9	12000
    23:05	-24.5	13000
    using signal generator for stable signal		
            
            
        maplin	voltreg
    0	11.8	11.08
    01:00	11.88	11.11
    01:30	11.9	11.12
    02:00	11.91	11.14
    02:30	11.92	11.145
    03:00	11.93	11.147
    04:30	11.94	11.156
            
    Next time: check Colpitt's with own coil to see frequency variation to 3dp with various lumps of metal at various base frequency		
        allow Colpitt's to run free and see how frequency changes with time	
            
21-Aug	PLL: 10% frequency = 300mv p2p 		
    t/f 3mv = 0.1% frequency change		
    currently 6.3v across the coil		
    use 1M pot across P6 to GND to compare to P7		
    Maplin power supply and +/- 6v voltage regulator		
    Resting PLL and colpitts frequency of 11.9khz		
    V_free = 45.5mv		
    V_alu (twixt) = 47.6		
    V_ferr = 43.6		
    Next time: Connect diff amp to Pot vs 7 to drive input voltage swing		
            
24-Aug	Proved that PLL works best at locked frequency. V-diff is ~30mV when locked		
    Colpitts vs Op-amp oscillators no significant difference in output change		
    Use coil facing the correct direction!		
    Pin 6 cannot drive a voltage divider as the pot doesn’t have enough range at the top end		
    Altering free-running VCO frequency to drive v-diff to 0 significantly reduces sensitivity		
    Next time: consider driving a voltage divider from a summing amp from pin6 if its voltage does vary		
        create the diff amp circuitry - ?do we need filters from here on in…	
            
18-Sep	Proved 34mv difference between pins 6 and 7 when running with identical frequencies at 12.1v supply		
    Next time: make a diff amp between 6 and 7, and amplify a set amount which won't saturate it, then potentially use the AD584 pure output as a reference voltage		
            
            
Rethink!			
            
Transistor-driven colpitts is the best choice			
2N2222 transistor, C1 6.8nF and C2 22nF, with R1 of 1.2k to give p2p of full power supply, and frequency of 80.85khz			
            
Circuit design requires a squarer, CD4046 PLL, and then integrator to zero the fluctuations before passing to the amplifier stages			
            
see VSCode README			
            
261125			
Found lock range is topping out at 87khz so amend lock range next time by raising minimum frequency on pin 12 as per readme			
            
28th Nov-			
Lock range of 9khz should encompass both 81khz small coil and 87khz large coil; will need to tweak.  			
next time = play with zeroing see if really needed. 			
board layouts = power supply, oscillator/PLL, amplifier, output board			
