# **Summary of visit UNM – July 2025**

This document summarizes the visit to UNM on July 10–11 2025. Participants: Marcos Inoñan (UTD), Brayan Estalla (JRO), Joaquin Verastegui, Greg Taylor, and Jayce Dowell.


## Site, Antennas, FEEs, Analog Path and Shelters

* Antenna spacing of 3 meters is not recommended; a minimum distance of 5 meters is advised by Greg Taylor. Mutual coupling effects at closer distances are difficult to quantify and may degrade performance.
* Each antenna is installed over a 3-meter square mesh ground screen.
* A single LMR-200 cable connects the FEE output directly to the panel. No additional connectors are required.
* In areas prone to lightning strikes (like Huancayo), it is recommended to divide the shelter panel into multiple isolated sub-panels. This helps prevent damage across the entire antenna array. In the event of a lightning strike, reflected powerful signals travel through a shared ground path and potentially destroy all connected antennas and FEEs. By isolating ground panel into smaller groups, only the affected group is damaged.

<p align="center">
  <img src="https://github.com/marcosinonan/JARGUS/blob/main/pictures/LWA-SV-entrance-panel.jpeg?raw=true" alt="Description of the image" width="400">
</p>
<p align="center"><em>Figure: Entrance panel divided in 2 sub panels at LWA-SV.</em></p>

* Ensure that all small gaps around the door are covered using an RF door finger stock to maintain proper shielding.
<p align="center">
  <img src="https://github.com/marcosinonan/JARGUS/blob/main/pictures/Rf%20Door%20Finger.jpeg?raw=true" width="400">
</p>
<p align="center"><em>Figure: RF door finger at LWA-SV.</em></p>
 
* A honeycomb grid is installed at the bottom of ARX and DRX racks. Cool air enters from the bottom of the rack that helps cooler air reach the boards more effectively. 

<p align="center">
  <img src="https://github.com/marcosinonan/JARGUS/blob/main/pictures/honeycomb.jpeg?raw=true" width="400">
</p>
<p align="center"><em>Figure: Honey comb filter at the bottom of ARX's rack at LWA-SV.</em></p>



* A redundant ventilation system is in place, including a backup air conditioning pump (Nor for the external temperature but for the temperature of boards when they are working. 

<p align="center">
  <img src="https://github.com/marcosinonan/JARGUS/blob/main/pictures/two%20pumps.jpeg?raw=true" alt="Description of the image" width="400">
</p>
<p align="center"><em>Figure: Redundant ventilation at LWA-SV.</em></p>



* A layer of wood is over the top of the shelter acts as an extra insulator 
<p align="center">
  <img src="https://github.com/marcosinonan/JARGUS/blob/main/pictures/insulator.jpeg?raw=true" alt="Description of the image" width="400">
</p>
<p align="center"><em>Figure: Insulator over the roof of the shelter at LWA-SV.</em></p>


* Greg Taylor believes that the current air conditioning setup in the JARGUS shelter is insufficient and recommends installing two additional units.
* An outrigger antenna is placed at a 300 m baseline for calibration, providing a known reference point for phase alignment (RG8 cable for reduce loss)

## Analog Receiver (ARX)
* Greg Taylor recommends using specialized racks that provide 40 dB of isolation to protect ARX boards.
* RG316 cables connect the panel to the ARX entrance, all same length. 
<p align="center">
  <img src="https://github.com/marcosinonan/JARGUS/blob/main/pictures/ARX-DRX-cable.jpeg?raw=true" alt="Description of the image" width="400">
</p>
<p align="center"><em>Figure: Cable between ARX output and DRX input panels at LWA-SV.</em></p>


* Model of power Supplies for ARX:  IVS1-5N0-3N0-60-A and IVS1-5I0-2I0-60-A


## Digital Processor
* Power supply Mean Well RCP-3K1UI-12 (RCP-1UI chassis, plus three RCP-1000-12 modules.)
* Beamforming is performed over a 20 MHz bandwidth for radioastronomy.
* LWA radioastronomy has 3 modes of acquisition:
  - Transient Buffer Wideband (TBW): Captures the full bandwidth.
  - Transient Buffer Narrowband (TBN): Provides a 100 kHz bandwidth; this mode is planned to be removed in future versions.
  - Correlation mode (form baselines and autocorrelation products with full linear polarization) 
* According to Jayce Dowell, beam switching time between positions is approximately 20 ms (GPU servers).


## Data Recording
* For radio-astronomy The system requires 7 servers, each equipped with 2 GPUs, for real-time processing: https://www.mitaccomputing.com/Barebones_TN83B8251_B8251T83E8HR-2T-N-EDA_EN~description

<!-- * Two switches are required, 1 between ZCU and Servers (optical fiber SFP+) and other between MCS and ZCU boards (RJ-45) -->

## Additional Notes
* The development of the radio astronomy system (ZCU102) is still in progress; several tests remain pending. Once completed, the firmware and GPU server implementations will be made available.
* Some structures are build to hold the ARX and ZCU + Digitizer boards on the Rack. 

<p align="center">
  <img src="https://github.com/marcosinonan/JARGUS/blob/main/pictures/Structures-2.jpeg?raw=true" alt="Description of the image" width="400">
</p>
<p align="center"><em>Figure: Aluminium structure to hold ARX/ZCU + 2 digitizer boards.</em></p>


<p align="center">
  <img src="https://github.com/marcosinonan/JARGUS/blob/main/pictures/Structures-4.jpeg?raw=true" alt="Description of the image" width="400">
</p>
<p align="center"><em>Figure: ARX boards over aluminium structure .</em></p>

<p align="center">
  <img src="https://github.com/marcosinonan/JARGUS/blob/main/pictures/Structures-3.jpeg?raw=true" alt="Description of the image" width="400">
</p>
<p align="center"><em>Figure: Metalic sheet to hold ZCU + 2 digitizer boards.</em></p>

<p align="center">
  <img src="https://github.com/marcosinonan/JARGUS/blob/main/pictures/Structures-1.jpeg?raw=true" alt="Description of the image" width="400">
</p>
<p align="center"><em>Figure: ZCU + 2 digitizer boards over aluminium structure.</em></p>



