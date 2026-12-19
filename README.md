# PCB Business Card
 
A custom PCB business card built around an ultra-low-power **STM32L432KCUx** microcontroller. It drives an **8x8 LED matrix** through shift registers and multiplexing to show animations and run small custom programs, which you interact with through **4 buttons**.
 
<!-- Add a photo of the card here -->
<p align="center">
  <img src="docs/images/3d_front.png" alt="Front" width="45%">
  <img src="docs/images/3d_back.png" alt="Back" width="45%">
</p>
<!-- ![PCB business card front](docs/images/3d_front.png)
![PCB business card back](docs/images/3d_back.png) -->
<p align="center">
  <img src="docs/images/schematic_image.png" alt="Schematic" width="500">
</p>
<p align="center">
  <img src="docs/images/layout_full.png" alt="Layout" width="500">
</p>

 
## Features
 
- **Ultra-low-power MCU:** STM32L432KCUx (Arm Cortex-M4)
- **8x8 LED matrix:** 64 LEDs driven through shift registers
- **Multiplexed display:** rows are scanned quickly so a few pins can drive the whole matrix
- **Animations and custom programs:** built-in animations plus room for your own programs
- **4 user buttons:** for moving between and interacting with programs
 
## How It Works
 
The STM32 sends data out to a chain of shift registers, which expand a few GPIO pins into enough outputs to drive the LED matrix. The display is multiplexed: one row lights at a time, and the rows are cycled fast enough that the whole image looks steady. The four buttons are read by the MCU to switch animations and control the programs.
 
## Hardware
 
| Component | Part |
| --- | --- |
| Microcontroller | STM32L432KCUx |
| Display | 8x8 LED matrix |
| LED driver | 74AHC595 Shift register |
| Input | 4 push buttons |
 
<!-- Fill in the shift register part number, power source, and board dimensions -->
 
## Repository Structure
 
```
├── hardware/   # Schematic, PCB layout, and Gerber files
├── firmware/   # STM32 source code
└── docs/       # Images and extra documentation
```
<!-- ## Getting Started -->
 
<!-- ### Building the Firmware -->
 
<!-- Describe your toolchain, e.g. STM32CubeIDE or arm-none-eabi-gcc + make -->
 
<!-- ### Flashing -->
 
<!-- Describe how to program the board, e.g. ST-Link over SWD -->
 
<!-- ## Adding Your Own Programs -->
 
<!-- Explain how to write a new animation or program and hook it up to the buttons -->
 
<!-- ## License -->
 
<!-- Add your license, e.g. MIT --> -->
 

