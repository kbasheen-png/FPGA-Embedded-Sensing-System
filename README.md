# FPGA-Based Embedded Sensing System

Digital Design and Computer Architecture coursework at Glasgow Caledonian University.

## Objective

Integrate digital sensing and output peripherals with a processor-based FPGA system, using memory-mapped I/O and distance-based control.

## Technical approach

- Designed and simulated RTL using Verilog HDL and Xilinx Vivado.
- Integrated ultrasonic sensing, RAM, RGB LEDs, and a seven-segment display.
- Implemented distance threshold logic and memory reads.
- Used simulation testbenches to check individual peripherals and system behaviour.
- Programmed the FPGA board and performed hardware troubleshooting.

## Verification results

| Test activity | Reported result |
| --- | --- |
| Lab 2 simulation | Sensor distance, RAM and output checks passed |
| Lab 3 simulation | Distance threshold checks passed |
| Physical board programming | Completed |
| LED switches | Worked during hardware testing |
| Distance display and RGB response | Unresolved hardware integration issues |

Simulation success does not establish complete physical operation. The remaining hardware issues would require systematic pin, timing and integration checks before claiming full functionality.

## Technologies

Verilog HDL · Xilinx Vivado · FPGA · RTL · digital logic · processor architecture · memory-mapped I/O · testbenches

## Repository status

Documentation-only portfolio entry. Source code, testbench files, diagrams and assessment material are not published pending university and team permissions. Future additions may include a clean original demonstration, block diagram and verified results.

[Back to engineering portfolio](https://github.com/kbasheen-png)
