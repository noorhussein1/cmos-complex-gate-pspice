# CMOS Complex Gate: Design, Timing Analysis and Transistor Sizing

Transistor-level design and PSpice simulation of a static CMOS gate implementing **Y = NOT(A·B + C)**: DC transfer characteristics, propagation delay, and PMOS sizing for balanced delays.

Course project, Electrical Engineering, Tel Aviv University. Done in a team of two.

## Goal

Design the gate, predict its delays by hand, check the prediction in simulation, and size the PMOS network so that the rising and falling delays match.

## Tools

- OrCAD Capture / PSpice (schematic, DC sweep, transient analysis)
- MOSFET level-1 model, VDD = 5 V, |VT| = 1 V, L = 1 µm, initial W = 10 µm

## What was done

1. Extracted the NMOS process parameter from the simulated I-V curve: k' = 20 µA/V² (saturation).
2. Designed the pull-down network (A and B in series, in parallel with C) and its dual pull-up network.
3. Measured the voltage transfer characteristic with no load, a 1 pF load and a 12 kΩ load.
4. Calculated the delays with the average-current method and compared them with transient simulation (1 nF load).
5. Swept the PMOS width to balance tpHL and tpLH.

## Results

### DC transfer characteristic (input C switching, A = B = 0)

| Load | VOH | VM | VIL | VIH |
|---|---|---|---|---|
| None / 1 pF | 5.00 V | 2.50 V | 2.059 V | 2.872 V |
| 12 kΩ | 4.257 V | 2.195 V | 1.640 V | 2.718 V |

A capacitor does not change the DC curve. A resistive load draws static current, which lowers VOH and shifts the switching point.

### Delay, near-ideal input step, 1 nF load, Wp = Wn = 10 µm

| Parameter | Hand calculation | Simulation | Difference |
|---|---|---|---|
| tpHL | 1.68 µs | 1.570 µs | 7.0% |
| tpLH | 3.36 µs | 3.143 µs | 6.9% |
| tp | 2.52 µs | 2.357 µs | 6.9% |
| tr | 8.10 µs | 7.273 µs | 11.4% |
| tf | 4.05 µs | 3.803 µs | 6.5% |

### PMOS sizing, 10 µs input ramps, 1 nF load

| Wp | tpHL | tpLH | Mismatch |
|---|---|---|---|
| 10 µm | 3.846 µs | 4.505 µs | 0.659 µs |
| 12 µm | 3.856 µs | 3.977 µs | 0.121 µs |
| 13 µm | 3.866 µs | 3.743 µs | 0.123 µs |

The mismatch changes sign between Wp = 12 µm and 13 µm, so the balanced width lies between them. Sizing cut the mismatch by about 81%.

## My role

This was a two-person project, and I worked on every stage of it:

- Designed the pull-up and pull-down networks and drew the schematic in OrCAD Capture
- Calculated the rise, fall and propagation delays by hand
- Ran the DC and transient simulations and measured the results from the waveforms
- Swept the PMOS width to balance the rising and falling delays
