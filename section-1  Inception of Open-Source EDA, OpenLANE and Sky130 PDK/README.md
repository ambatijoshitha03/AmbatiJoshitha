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
