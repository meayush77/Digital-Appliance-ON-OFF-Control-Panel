DIGITAL APPLIANCE ON/OFF CONTROL PANEL
Group 8 | CSE 2596 – FPGA Programming for IoT | Third Semester 

Platform: Vicharak Shrike Lite · HDL: Verilog · Design: Combinational logic
A three-channel FPGA prototype demonstrating independent digital appliance ON/OFF control using physical switches and LEDs.

Contents
- Project team
- Objective and operation
- Hardware and diagrams
- Repository contents
- Complete implementation
- Simulation
- Firmware and generated-file status
- GitHub submission

Team
- Adarsh Kumar Tiwary — Group Leader
- Dibyanshu Mishra — Team Member
- Ayushman Samanta — Team Member
- Kumar Sanchit — Team Member

Faculty mentors
- Dr. Biswaranjan Swain
- Dr. Anindita Chakraborty

Objective and operation
- Objective: Independently control three LEDs representing appliances using three slide switches.
- Input logic: Active-low switch inputs.
- Output logic: Active-high LED outputs.
- RTL equations: led1 = ~sw1, led2 = ~sw2, led3 = ~sw3.
- Output enables: Held high throughout operation.
- Clock: Not required for this combinational design.

Scope: This prototype does not directly switch mains appliances or provide internet connectivity.

Hardware
Component	Purpose
Vicharak Shrike Lite	FPGA logic and RP2040 programming interface
3 slide switches	Independent digital inputs
3 LEDs	Appliance status indicators
10 kΩ pull-up resistors	Defined switch input levels
330 Ω LED resistors	Current limiting
Breadboard and jumper wires	Prototype connections
USB-C data cable	Power and programming

Important: Use 3.3 V logic and common ground. Verify actual connections against the conceptual circuit diagram before powering.

Block diagram
<img width="1500" height="820" alt="image" src="https://github.com/user-attachments/assets/fec70775-f7fa-4e32-9128-52aad51f62ad" />

Circuit diagram
<img width="1589" height="656" alt="image" src="https://github.com/user-attachments/assets/612197a3-d927-4e0f-8e84-1e2148195ac8" />

Repository contents
- main.py — MicroPython FPGA loader.
- src/main.v — Supplied RTL source.
- docs/ — Setup guide and GitHub upload instructions.
- testbench/: self-checking testbench covering eight electrical input vectors.
- constraints/: GPIO mapping and commented XDC reference template.
- fpga_project/: original report screenshots and instructions for adding native project files.
- diagrams/: block diagram, circuit and board pinout.
- simulation/: expected waveform and truth table.
- hardware_photos/: eight original photographs.

Complete step-by-step implementation
Workflow: Tool setup → Verilog synthesis → I/O mapping → Bitstream generation → Firmware setup → FPGA programming → Hardware testing
1. Install the development tools (Windows)
- Open the official Shrike repository and follow its Documentation and Pinouts links.
- Install Renesas Go Configure Software Hub (ForgeFPGA Workshop) and Thonny IDE.
- Refer to the board pinout in diagrams/board_pinout.png. GPIO signals are 3.3 V compatible.

2. Create the FPGA project
3. Open Go Configure Software Hub and select Start new project.
4. Search for bb and select SLG47910V (Rev BB), as shown in the supplied procedure. Confirm the part matches your board.
5. Name the project appliance_panel, choose a folder and click Create.
6. In Project settings, follow the operating-condition selections in the supplied guide (page 8); verify they are appropriate for the board. Click OK.
7. Double-click the blue FPGA core and maximize ForgeFPGA Workshop.
8. Open the main Verilog source and insert the contents of src/main.v. Set appliance_panel as the top module.
9. Save and click Synthesize. Check the synthesis log and resolve errors.
10. Assign GPIO pins in I/O Planner

Open I/O Planner and use the following project-specific assignments (from the project repository). Verify them against the actual board project before generating the bitstream.

FPGA function	Package pin	RTL port	Setting
GPIO7_IN	[PIN 20]	sw1	Input, pull-up
GPIO0_IN	[PIN 13]	sw2	Input, pull-up
GPIO12_IN	[PIN 3]	sw3	Input, pull-up
GPIO1_OUT	[PIN 14]	led1	Output
GPIO1_OE	[PIN 14]	led1_en	Output enable
GPIO18_OUT [PIN 9]	led2	Output
GPIO18_OE	[PIN 9]	led2_en	Output enable
GPIO15_OUT	[PIN 6]	led3	Output
GPIO15_OE	[PIN 6]	led3_en	Output enable

The output-enable ports are held high by the Verilog code. The switch inputs are active-low. Use the pull-up setting and/or the documented external pull-up wiring. See constraints/gpio_pins.csv and all four files in fpga_project/io_planner_screenshots/.

The XDC file is a reference template only; native ForgeFPGA pin assignments are made in I/O Planner.

 Generate the FPGA bitstream
 
 Save the project and click Generate Bitstream.
 
 Inspect the build log. This combinational design does not use a clock; review clock-related warnings in that context, but do not ignore actual errors.
 
 Open the generated project folder, typically fpga/build/bitstream/.
 
 Locate FPGA_bitstream_MCU.bin. Use this MCU-format binary, not the FLASH_MEM or OTP variant.
 
 Keep the filename unchanged to match main.py.
 
 Copy the genuine generated binary into the repository root alongside main.py and retain the native FPGA project files under fpga_project/.
 
 Install Shrike Lite MicroPython firmware (first-time setup)
 
Firmware is the software running on the RP2040 microcontroller. It provides the built-in shrike library used to transfer the FPGA configuration to the Renesas FPGA.

File	Function
shrike-lite-micropython.uf2	Installs custom MicroPython firmware on RP2040
FPGA_bitstream_MCU.bin	Contains the generated FPGA configuration
main.py	Loads the FPGA configuration at startup
Installation procedure
1. Visit official Vicharak firmware releases.
2. Download shrike-lite-micropython.uf2 for the RP2040 Shrike Lite. Do not use generic Pico firmware or firmware for a different Shrike model.
3. Disconnect the board. Hold BOOT/BOOTSEL while connecting it to the computer with a USB-C data cable, then release the button.
4. Open Windows File Explorer. Find the RPI-RP2 removable drive.
5. Copy the UF2 file to that drive. Wait for the drive to disappear and the board to reboot.
6. Reconnect normally without holding BOOT if needed.
7. Verify firmware in Thonny
8. Open Thonny and choose MicroPython (Raspberry Pi Pico) and the detected COM port using the interpreter selector.
9. In the Shell enter:
import shrike
print(dir(shrike))
The result should contain flash without an ImportError. If not, check the firmware, interpreter, cable and COM port.
7. Upload the bitstream and main.py
8. In Thonny select View > Files.
9. In the computer file pane navigate to the generated FPGA_bitstream_MCU.bin.
10. Right-click it and choose Upload to the Raspberry Pi Pico/device root.
11. Open the repository's main.py in Thonny. Its complete contents are:
import shrike
shrike.flash("FPGA_bitstream_MCU.bin")
5. Use File > Save as, choose Raspberry Pi Pico and save as main.py in the device root. Confirm both files appear in the device pane.
6. Press the board's RESET button. MicroPython runs main.py at startup and loads the FPGA configuration. Check the Thonny Shell for errors.
Do not run this script using desktop CPython or install an unrelated shrike package from pip. The custom board firmware supplies the library.
8. Connect and test the hardware
Disconnect power before wiring. Connect three switches to the assigned input GPIOs with pull-ups to 3.3 V and switching to ground. Connect each LED to its assigned output through a 330 ohm current-limiting resistor, with common ground. Follow the project circuit diagram. Reconnect power and check all eight combinations.
Electrical inputs sw1 sw2 sw3 -	Respective LED outputs led1 led2 led3.

When a switch is on, it connects its pin to ground. The pin reads 0. When a switch is off, a pull-up resistor keeps the pin at 1. The FPGA flips each input. So a switch on gives an LED on. The three channels work on their own. Three switches give eight possible states.

<img width="711" height="362" alt="image" src="https://github.com/user-attachments/assets/d7b6d7fb-4f34-4f78-a2f1-f940d3b2c64c" />

Simulation (Icarus Verilog and GTKWave)

From the repository root, with Icarus Verilog installed:

iverilog -g2012 -s appliance_panel_tb -o panel.vvp src/main.v testbench/appliance_panel_tb.v

vvp panel.vvp

gtkwave panel.vcd

The testbench stops on a mismatch. 
Electrical inputs 000 produce LED outputs 111; inputs 111 produce outputs 000. 
The included waveform is expected behaviour, not an actual simulation capture. 
The testbench has not been executed in the packaging environment.

Firmware and generated-file status
Before programming and submission
- main.py is included and uses the exact MCU bitstream filename.
- The custom UF2 firmware is available from the official release link above; no firmware binary is bundled.
- The genuine FPGA_bitstream_MCU.bin and native ForgeFPGA project were not supplied. Generate or recover them from the actual project before programming and final submission. No placeholder binary is provided.
- The Python script has not been run on physical hardware here.
GitHub submission
Final submission checklist
- [ ] Add genuine native FPGA project files and generated MCU bitstream.
- [ ] Run simulation and add actual results.
- [ ] Confirm the constraint-file requirement with faculty.
- [ ] Add the YouTube demonstration link.
- [ ] Verify repository access and submit through the group leader.
Extract the ZIP, open the repository folder in VS Code and follow docs/GITHUB_UPLOAD.md. Add the actual generated project files, simulation results and YouTube demonstration link before the group leader submits the form. Verify access permissions and do not publish private student information. The XDC reference is not a native ForgeFPGA constraint file; confirm the faculty requirement.
References
- Supplied Step by Step Procedure, pages 1–13 (tool setup and FPGA build), 14–17 (firmware), 18–21 (bitstream transfer and reset), 22 (example prototype). The supplied guide demonstrates one switch; the GPIO table and RTL above are adapted to Group 8's three-channel design.
- Vicharak Shrike repository
- Official firmware releases
