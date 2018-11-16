# Design goals

* 90 Gsps equivalent sample rate
* Fairly high vertical resolution (12+ bits)
* Equivalent time SAR ADC for low cost traded against WFM/s
* 50 ohm single ended input. Can connect external differential amplifier or Z0 probe
* Focus is on plotting eyes of incoming high speed serial streams. SGMII/1000base-X is a minimum requirement, higher rate is desirable. NB6L295MMNG can do up to 2.5 Gbps.

## ideas for next version
* HMC856 can do 28 Gbps with 3ps tap size (333 Gsps o_O), however it's almost $300 and has a max delay of 100 ps. We'd have to cascade it with something else to get coarse resolution.
* HMC910 can do 32 Gbps with continuously variable analog delay but maxes out at 70 ps. Almost $400.

# Trigger subsystem

# Misc notes

HMC674 on incoming differential data for trigger

NB6L295 delay line
This forms a DLL locked to the incoming signal
Need to delay a minimum of one UI on a PRBS so we see both rising and falling edges. Multiple UIs ideal to allow for ISI
Sample at ~11 ps steps along the waveform
Obviously need to calibrate somehow, probably measure a predictable ramp or something?

NB7L14M fanout buffer

Take (delayed) output of trigger circuit and drive a second HMC674

Use our standard DAC flow to generate analog reference voltages
We'll get a "stacked" graph where each point is "% of time voltage was above X".
Need to subtract sum of lower voltages from each point and do many acquisitions / filtering to compensate.

Comparator: 85 ps Tpd
SY58051AUMG: 2-AND/NAND/NOR up to 8 GHz, <160 ps Tpd
NB7V52M-D: 10 GHz DFF w/ async reset, 200 ps Tpd, 15 ps setup, 20 ps hold, 200ps reset recovery, 1 ns reset pulse

We need to gate acquisition somehow so that FPGA can sample the results.
Gating points:
	* trigger latch enable
	* trigger output
	* something after the comparator?

Basic flow:
	Trigger goes low to high
	Delayed trigger is still low, ADC comparator latch is transparent
	Delayed trigger goes low to high, ADC comparator latches input data
	We need to prevent the delayed trigger from going low again within the next UI.
	At 1.25 Gbps, UI is 800 ps. Min spacing between rising edges is double tat (1600 ps)
	Delay is usually be greater than one UI so there might be one on the pipeline already! We need to gate before delay

	Gating: Trigger output AND enable. When enable is low, trigger is held low.

	Latch status is held in a DFF clocked by the data itself.
	Chain of four DFFs. First input hard wired high. All clocked by trigger.
	Reset all DFFs: all low
	Use another gate: DFF3 && !DFF4
	Upon reset we get a trigger event 3 pulses later that is one UI long.
	We can phase shift the DFF clock to ensure there's a good eye around the latch enable.
