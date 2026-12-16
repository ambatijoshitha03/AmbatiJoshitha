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

### 16-Mask CMOS Fabrication Process
## <img width="949" height="494" alt="Screenshot 2026-12-13 100925" src="https://github.com/user-attachments/assets/9db34416-6d4a-41ec-b5b2-9be411cadd61" />
## <img width="959" height="538" alt="Screenshot 2026-12-13 101815" src="https://github.com/user-attachments/assets/caa02f07-9a89-4388-9448-f7ad5d7b0645" />
## <img width="959" height="538" alt="Screenshot 2026-12-13 101840" src="https://github.com/user-attachments/assets/546596ca-e943-4531-8274-23c306bab493" />
The fabrication process begins with the selection of a lightly doped p-type silicon substrate. Layers of silicon dioxide, silicon nitride, and photoresist are deposited on the wafer surface. Using photolithography and Mask 1, active regions for the transistors are defined. The wafer is then placed in an oxidation furnace where field oxide grows in the exposed regions. This process, known as Local Oxidation of Silicon (LOCOS), provides isolation between devices and forms the characteristic Bird's Beak structure.

## <img width="955" height="536" alt="Screenshot 2026-12-13 102222" src="https://github.com/user-attachments/assets/60caab31-60c1-465f-925c-82ca79e69865" />
## <img width="959" height="539" alt="Screenshot 2026-12-13 102316" src="https://github.com/user-attachments/assets/5a2c70d4-9bea-495f-9c4f-fbce4ab41a11" />
## <img width="959" height="536" alt="Screenshot 2026-12-13 102510" src="https://github.com/user-attachments/assets/fa63b472-5077-447b-baeb-0c18cec4a58c" />
### Well and P-Well Formation
The formation of N-well and P-well regions is an important step in the CMOS fabrication process. Using photolithography and ion implantation, specific dopants are introduced into selected regions of the silicon substrate. Boron ions are implanted to create the P-well region, while phosphorus ions are used to form the N-well region.
After implantation, the wafer is subjected to a high-temperature drive-in diffusion process. This allows the implanted impurities to diffuse deeper into the substrate, forming well-defined N-well and P-well regions that serve as the foundation for PMOS and NMOS transistor fabrication

## <img width="946" height="539" alt="Screenshot 2026-12-13 102825" src="https://github.com/user-attachments/assets/b655b024-d250-4eb8-bcc0-230e3e3f9d10" />
## <img width="809" height="463" alt="Screenshot 2026-12-13 102910" src="https://github.com/user-attachments/assets/c6b9cff6-7f39-479f-bfa6-7f52a9915f88" />
## <img width="894" height="524" alt="Screenshot 2026-12-13 103100" src="https://github.com/user-attachments/assets/ceaa6d5e-bff1-4b9e-a09d-792aa3f002e3" />
### Gate Formation
After the formation of N-well and P-well regions, the gate formation process is carried out. To achieve the desired threshold voltage, controlled ion implantation is performed in the respective well regions. Boron is implanted in the PMOS region, while phosphorus or arsenic is implanted in the NMOS region to adjust the electrical properties of the transistors.
The previously formed oxide layer is then removed using hydrofluoric (HF) acid and a high-quality thin gate oxide layer is regrown. This thin oxide plays a critical role in controlling the channel current through the gate terminal.
A polysilicon layer is subsequently deposited over the gate oxide and later patterned using photolithography and etching processes. The resulting polysilicon structure forms the transistor gate, which controls the switching operation of the CMOS device.
Proper gate formation is essential because transistor performance, threshold voltage, switching speed, and power consumption are all influenced by the gate structure and oxide quality.

## <img width="947" height="458" alt="Screenshot 2026-12-13 103651" src="https://github.com/user-attachments/assets/a8ca6986-b097-43be-8a27-a4fb15b0071e" />
## <img width="875" height="476" alt="Screenshot 2026-12-13 103807" src="https://github.com/user-attachments/assets/55219f4c-b2b1-4613-86c4-14358ce06643" />
## <img width="904" height="502" alt="Screenshot 2026-12-13 103854" src="https://github.com/user-attachments/assets/ae354e31-6dae-44f1-b3db-df14d4bae0b0" />
### Lightly Doped Drain (LDD) Formation
Lightly Doped Drain (LDD) formation is introduced to reduce the electric field near the drain region of MOSFETs. Using photolithography and ion implantation, lightly doped source and drain extensions are created on both NMOS and PMOS devices. Phosphorus is implanted to form N-type regions, while boron is used for P-type regions. The LDD structure helps minimize hot electron effects and improves device reliability. This process is particularly important in deep submicron CMOS technologies.

## <img width="794" height="455" alt="Screenshot 2026-12-13 104117" src="https://github.com/user-attachments/assets/b736b540-addb-424c-93fb-94af9af7be74" />
## <img width="950" height="418" alt="Screenshot 2026-12-13 104239" src="https://github.com/user-attachments/assets/23f66f94-3085-40ae-bad8-e1286a91da95" />
## <img width="932" height="448" alt="Screenshot 2026-12-13 104323" src="https://github.com/user-attachments/assets/28370ac3-2a55-48f5-aadd-f7217257e8b5" />
## <img width="823" height="479" alt="Screenshot 2026-12-13 104355" src="https://github.com/user-attachments/assets/ab331038-def3-457c-ad90-19309052e3c5" />
## <img width="868" height="368" alt="Screenshot 2026-12-13 104435" src="https://github.com/user-attachments/assets/27f61d4c-075f-43a2-a028-e5d296a16a78" />
## <img width="815" height="429" alt="Screenshot 2026-12-13 104718" src="https://github.com/user-attachments/assets/e67940d3-6d77-4d68-8895-70d4666d44bb" />
### Source and Drain Formation
After the formation of LDD regions, heavily doped source and drain regions are created through ion implantation. A thin screen oxide layer is used to prevent channeling during implantation and improve dopant distribution. Arsenic is implanted to form N+ regions for NMOS transistors, while boron is implanted to form P+ regions for PMOS transistors. High-temperature annealing is then performed to activate the dopants and repair crystal damage caused during implantation. This process completes the source and drain regions, enabling efficient current flow in the CMOS device.

## <img width="779" height="446" alt="Screenshot 2026-12-13 104947" src="https://github.com/user-attachments/assets/4a67d806-677a-4114-a777-fbdc74248901" />
## <img width="706" height="333" alt="Screenshot 2026-12-13 142947" src="https://github.com/user-attachments/assets/abe0fca8-53df-4477-a428-adaa118f0035" />
### Contacts and Interconnect Formation
After the source and drain regions are formed, contacts and local interconnects are created to electrically connect different parts of the transistor. Titanium Nitride (TiN) is deposited and patterned to provide low-resistance connections, while unwanted TiN regions are removed using RCA cleaning. Higher-level metal layers are then formed to establish connections between different devices on the chip. Contact holes and vias are introduced to connect multiple metal layers, enabling signal and power routing throughout the integrated circuit. These interconnect structures complete the electrical connectivity required for circuit operation.

## Opening CMOS Inverter Layout in Magic

## <img width="1920" height="892" alt="Screenshot from 2026-12-14 18-38-43" src="https://github.com/user-attachments/assets/929ef93c-4134-4f20-ae34-2e05e7611ec4" />
#
To access the standard cell design directory and load the required Sky130 technology file before opening the CMOS inverter layout in Magic.

## <img width="1920" height="892" alt="Screenshot from 2026-12-14 18-40-41" src="https://github.com/user-attachments/assets/8ffd855f-deeb-4a00-b8d6-d64beb7f7894" />
#
To load and visualize the CMOS inverter layout in Magic for studying its physical design and layer structures.

## <img width="1920" height="892" alt="Screenshot from 2026-12-14 18-45-35" src="https://github.com/user-attachments/assets/deca79d1-8f59-4f8e-9083-4bebe27329ec" />
## <img width="1920" height="892" alt="Screenshot from 2026-12-14 18-46-03" src="https://github.com/user-attachments/assets/6436cd0d-d2bb-49ab-b759-c48f033b8743" />
#
To inspect and identify the layers and devices present in the layout using the `what` command in the tkcon window.

## Identifying PMOS Layers in Magic Layout

## <img width="1920" height="892" alt="Screenshot from 2026-12-14 18-50-02" src="https://github.com/user-attachments/assets/2332af70-416a-49f4-b663-c35a84b6eba4" />
#
To inspect the PMOS region of the CMOS inverter layout and identify the layers associated with the PMOS transistor using the `what` command.
## Identifying NMOS Layers in Magic Layout

## <img width="1920" height="892" alt="Screenshot from 2026-12-14 18-50-48" src="https://github.com/user-attachments/assets/79b6e1d0-a052-4c2c-879c-d2c2de8c2110" />
#
To examine the NMOS region of the CMOS inverter layout and verify the corresponding layers and labels present in the design.

## Layout Extraction using Magic

## <img width="1920" height="892" alt="Screenshot from 2026-12-14 19-00-31" src="https://github.com/user-attachments/assets/496f44e9-f918-46b3-86aa-62521e1369b8" />
#
To extract the inverter layout and generate an extraction file (`.ext`) for further SPICE netlist generation and circuit characterization.

## Measuring Layout Dimensions in Magic
## <img width="1920" height="892" alt="Screenshot from 2026-12-15 17-32-02" src="https://github.com/user-attachments/assets/2ca8fbe8-1c7e-43bb-ad0f-30b357420471" />
To verify the dimensions and coordinates of the CMOS inverter layout using the box command in Magic.
## Modifying the Extracted SPICE Netlist
## <img width="1920" height="892" alt="Screenshot from 2026-12-14 19-30-59" src="https://github.com/user-attachments/assets/996a367e-0aa5-4fde-b177-54bca43f4d2d" />
To edit the extracted SPICE file and define simulation parameters, voltage sources, capacitances, and transistor models for circuit characterization.
## CMOS Inverter Simulation using ngspice
## <img width="1837" height="660" alt="Screenshot from 2026-12-15 11-50-42" src="https://github.com/user-attachments/assets/afcb29b1-f373-4032-bfc5-8f2e6ceb875b" />
## <img width="1920" height="892" alt="Screenshot from 2026-12-15 11-51-03" src="https://github.com/user-attachments/assets/0b8b0089-404c-4313-b80a-ad0ae9b87d84" />
To simulate the extracted CMOS inverter netlist in ngspice and observe the transient response of the input and output waveforms.
## Measuring Rise Time and Fall Time
## <img width="1920" height="892" alt="Screenshot from 2026-12-15 11-53-44" src="https://github.com/user-attachments/assets/e194b779-0771-4064-9727-6311823dcb46" />
To analyze the switching characteristics of the CMOS inverter by measuring the rise and fall transitions from the simulated waveform.
## Waveform Analysis in ngspice
## <img width="1918" height="432" alt="Screenshot from 2026-12-15 11-58-01" src="https://github.com/user-attachments/assets/ce9ba6f0-5018-4bb1-98d3-63cb727977bc" />
To obtain numerical values from the transient simulation waveform for timing parameter calculations.
## Timing Characterization
The transient response of the extracted CMOS inverter was analyzed using ngspice. Rise time was calculated from the output waveform by measuring the time required for the signal to transition from 20% to 80% of its final value.
**Rise Time = 0.05107 ns**
Similarly, fall time, propagation delay, and other timing parameters can be obtained from the simulated waveforms to characterize the performance of the standard cell.
## DRC Rule Verification in SKY130 Using Magic

## <img width="1920" height="892" alt="Screenshot from 2026-12-15 13-59-39" src="https://github.com/user-attachments/assets/a85bb981-537e-47b7-8d14-0f2a30fa3e4b" />
## <img width="1920" height="892" alt="Screenshot from 2026-12-15 14-00-15" src="https://github.com/user-attachments/assets/72f04ce0-a33b-405d-9c14-f751796f4147" />
## <img width="1920" height="892" alt="Screenshot from 2026-12-15 14-00-30" src="https://github.com/user-attachments/assets/0de5576a-9c0f-4251-8879-12927a2302f0" />
## layout 
## <img width="1920" height="892" alt="Screenshot from 2026-12-15 14-39-31" src="https://github.com/user-attachments/assets/ccc46e89-bf88-42b8-b462-f40182849e43" />
## <img width="1920" height="892" alt="Screenshot from 2026-12-15 14-55-11" src="https://github.com/user-attachments/assets/37b45a6c-3352-49c9-864b-580d7166d902" />
## <img width="1920" height="892" alt="Screenshot from 2026-12-15 14-55-35" src="https://github.com/user-attachments/assets/c60359d0-329e-4e62-856d-3b231cb8522f" />
## <img width="1920" height="892" alt="Screenshot from 2026-12-15 14-57-43" src="https://github.com/user-attachments/assets/f41c46ee-22a4-4017-9ad9-cc0e00d85f32" />
## <img width="884" height="451" alt="image" src="https://github.com/user-attachments/assets/327161ee-ca7f-46cd-88b4-0703cca32279" />


































