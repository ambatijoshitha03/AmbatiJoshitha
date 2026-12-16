## ## Overview

This session focused on the design and characterization of a CMOS inverter using Magic and ngspice. The workflow began with understanding SPICE deck creation and CMOS inverter operation, followed by simulation in ngspice to analyze the voltage transfer characteristics and switching behavior of the inverter.

The inverter layout was then explored in Magic to study the various layers, device structures, and interconnections present in a standard cell. After inspecting the layout, SPICE extraction was performed to generate the netlist from the physical design, and the extracted circuit was simulated to verify its functionality and timing characteristics.

The session also introduced the CMOS fabrication process, covering the major steps involved in manufacturing integrated circuits using the 16-mask fabrication flow. Finally, design rule checking (DRC) was carried out in Magic to examine layout verification, identify rule violations, and understand the process of correcting DRC errors in the Sky130 technology.

## CMOS Inverter SPICE Deck

## <img width="956" height="537" alt="Screenshot 2026-12-12 215229" src="https://github.com/user-attachments/assets/89a61eb8-1674-4bd8-8df9-0a6751f9b5e4" />
# 
The CMOS inverter circuit and the basic requirements of a SPICE deck were introduced. A SPICE deck contains component connectivity, component values, node identification, and node names required for circuit simulation.

## SPICE Deck Description for CMOS Inverter

## <img width="956" height="539" alt="Screenshot 2026-12-12 215811" src="https://github.com/user-attachments/assets/abe14011-c6f5-4470-ba5c-d0ee033df2ed" />
#
The SPICE netlist for the CMOS inverter was examined. The deck includes PMOS and NMOS transistor definitions, supply voltages, load capacitance, simulation commands, and model library files required for ngspice simulation.

## Voltage Transfer Characteristic (VTC) of CMOS Inverter

## <img width="959" height="539" alt="Screenshot 2026-12-12 220048" src="https://github.com/user-attachments/assets/9eae8df4-5738-4338-b50e-3340c2ec4dc6" />
#
The CMOS inverter was simulated, and the Voltage Transfer Characteristic (VTC) curve was obtained. The graph shows the relationship between input voltage and output voltage and helps determine the switching threshold of the inverter.

## CMOS Inverter Switching Threshold (Vm)

## <img width="959" height="527" alt="Screenshot 2026-12-12 220650" src="https://github.com/user-attachments/assets/bf569420-79d0-4101-b898-fc2092b281aa" />
#
The Voltage Transfer Characteristics (VTC) of the CMOS inverter were analyzed to determine the switching threshold voltage (Vm). The switching threshold is the point where the input voltage (Vin) equals the output voltage (Vout). It indicates the operating point at which both NMOS and PMOS transistors contribute to the switching process.

## Static Behavior Evaluation of CMOS Inverter

## <img width="959" height="533" alt="Screenshot 2026-12-12 220851" src="https://github.com/user-attachments/assets/0da7ea10-e05a-4009-9e68-f40aa2fafdf4" />
#
The graph illustrates the different operating regions of the CMOS inverter during switching. At the switching threshold voltage, both transistors are active and the inverter transitions from logic HIGH to logic LOW. This parameter is important in evaluating the robustness of the inverter.
