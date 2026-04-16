# 7nm Cell Library Design & Characterization

## Overview
This project contains the schematic, layout, and characterization of fundamental standard cells designed using the ASAP7 7nm Predictive Technology Model. 

## Included Cells
* **Inverter**
* **NAND2**
* **NOR2**
* **D-Flip Flop (Negative edge-triggered, active-high reset)**

## Tools Used
* **Layout & Schematic:** Cadence Virtuoso
* **DRC & LVS:** Mentor Calibre 
* **Simulation:** Synopsys HSPICE 
* **Waveform Viewer:** Synopsys WaveView
* **Cell Characterization:** Synopsys PrimeLib 

## Project Structure
* `/schematics` - Contains schematic views and screenshots.
* `/layouts` - Contains final layout views and DRC/LVS reports.
* `/hspice` - Contains the HSPICE netlists (`.sp`) and transient testbenches.
* `/docs` - Contains the final PDF report with waveform results.

## How to Run (Example)
To run the HSPICE transient simulation for the Inverter:
1. Ensure you have the ASAP7 7nm TT models referenced in the netlist.
2. Run the simulation: `hspice Inverter_testbench.sp > inv_sim.lis`
3. View the results using Synopsys WaveView.

unable to upload all of the thing , if you need help , just contact me through GitHub: https://github.com/khayati11khayati-web
