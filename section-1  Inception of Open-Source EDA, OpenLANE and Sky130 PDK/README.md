# Chip Architecture and Pin Configuration

## <img width="785" height="451" alt="Screenshot 2026-12-15 224324 - Copy" src="https://github.com/user-attachments/assets/95faab6f-c710-4967-aaa2-7785a58e88e7" />

## 

The chip architecture diagram illustrates how different external connections are arranged around the main chip. These connections are called pins, and each pin is assigned a specific function.

The diagram includes GPIO pins for general-purpose input and output operations, power supply pins such as VDD and VSS, and communication-related pins for interfaces such as SPI and UART. It also shows analog connections and other control signals.

These pins act as an interface between the internal chip components and external devices. Understanding the pin configuration helps in identifying how the chip receives power, communicates with other components, and handles input and output signals

## Software, Instruction Set Architecture and Hardware

## <img width="934" height="539" alt="Screenshot 2026-12-15 224549" src="https://github.com/user-attachments/assets/8ca17972-3572-4e04-b5fd-13572d9017db" />

##

This diagram explains the relationship between application software, system software and hardware. Application programs are written using programming languages such as C and C++. A compiler converts the source code into instructions, and the assembler translates them into machine-level binary code.

The Instruction Set Architecture (ISA) acts as an interface between software and hardware. It defines the instructions that a processor can understand and execute. Finally, the hardware processes these instructions to perform the required operations.

This gives an overview of how software instructions are converted into a form that the processor can execute.

## OpenLANE ASIC Design Flow

## <img width="950" height="527" alt="Screenshot 2026-12-16 103043" src="https://github.com/user-attachments/assets/3dadfa8f-14e8-4aef-862f-fa1de483e05c" />

###

The OpenLANE ASIC flow describes the sequence of steps involved in converting an RTL design into a final chip layout. It starts with RTL synthesis, where the design is converted into a gate-level netlist. Static Timing Analysis (STA) and design checks are performed to evaluate the design.

The physical design stage includes floorplanning, placement, clock tree synthesis (CTS), optimization and routing. After routing, timing analysis and physical verification are carried out to check the design. Finally, the completed layout is converted into GDSII format, which is used for chip manufacturing.

This flow helps automate the major stages of ASIC design, from RTL code to the final physical layout.

## OpenLANE Setup and Design Preparation

## Objective
To launch OpenLANE in interactive mode and prepare the picorv32a design for the ASIC implementation flow.
Commands Used

cd Desktop
cd work/tools
cd openlane_working_dir
cd openlane

docker
pwd
ls -ltr

./flow.tcl -interactive

package require openlane 0.9

prep -design picorv32a


## Running OpenLANE in Interactive Mode

## <img width="1920" height="892" alt="Screenshot from 2026-12-14 11-40-46" src="https://github.com/user-attachments/assets/986f5560-173c-4ace-b79f-ad7d385e6eb8" />

##

In this step, I launched OpenLANE in interactive mode using the command ./flow.tcl -interactive and loaded the picorv32a design. The tool successfully read the configuration files, loaded the Sky130 PDK, and prepared the design environment. The terminal output confirms that the required LEF files were merged and the setup process completed successfully.

## Synthesis of picorv32a Design
# 
Command Used
run_synthesis

## <img width="1920" height="892" alt="Screenshot from 2026-12-14 11-43-43" src="https://github.com/user-attachments/assets/7d7a7e77-99ce-4350-ae5a-fb6a5c537476" />

##

After preparing the picorv32a design in OpenLANE interactive mode, I executed the run_synthesis command to perform logic synthesis. During this stage, the RTL design was converted into a gate-level netlist using the Sky130 standard cell library. The terminal output indicates that timing analysis was completed successfully and the synthesis process finished without any critical errors. The generated synthesis netlist was stored in the results directory for further implementation stages.

## Synthesis Report

## <img width="1920" height="892" alt="Screenshot from 2026-12-14 13-12-06" src="https://github.com/user-attachments/assets/b3a01392-1bd6-4cb4-8a65-832f85a70c3e" />
##
The synthesis report displays the statistics of the picorv32a design after logic synthesis. It includes the number of wires, wire bits, public wires, and the total number of standard cells used in the design. The report shows that the synthesized design contains 14,876 cells
## <img width="1920" height="892" alt="Screenshot from 2026-12-14 13-12-51" src="https://github.com/user-attachments/assets/ce125c6c-a54b-4151-97aa-991b917ef8cd" />
##
This section of the synthesis report shows the utilization of various Sky130 standard cells. The number of D Flip-Flops (sky130_fd_sc_hd__dfxtp_2) present in the design is 1613. The chip area reported after synthesis is 147712.9184 square microns.

Flop Ratio Calculation

Flop Ratio = Number of D Flip-Flops / Total Number of Cells

= 1613 / 14876

= 0.10842

Percentage of D Flip-Flops = 10.842%

## <img width="1920" height="892" alt="Screenshot from 2026-12-14 13-21-26" src="https://github.com/user-attachments/assets/1848621f-1ef8-4341-959c-f73d4a78ac2a" />
##
The synthesis statistics were verified from the generated report file 1-yosys_4.stat.rpt. This report contains detailed information regarding cell count, resource utilization, and area estimation produced by the Yosys synthesis tool.
Results
- Total Cells: 14876
- D Flip-Flops: 1613
- Flop Ratio: 0.10842
- D Flip-Flop Percentage: 10.842%
- Chip Area: 147712.9184 μm²




