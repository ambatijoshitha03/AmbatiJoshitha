# Floorplan and Power Planning

## Floorplan Generation using OpenLANE
#
The floorplanning and placement stages of the OpenLANE flow,The session started with understanding the various factors considered during floorplanning, such as core area, die area, utilization factor, aspect ratio, macros, IPs, power planning, pin placement, and standard cells.
After studying these concepts, the floorplanning process was executed for the picorv32a design. The generated reports and DEF files were examined to understand the physical dimensions of the design and the floorplan structure. The floorplan was then loaded into Magic for visualization and inspection.
The placement stage was performed next using OpenLANE. During this stage, standard cells were arranged within the core area while considering routing resources and design constraints. The placement results were also viewed in Magic to examine the arrangement of cells before proceeding to later stages of the physical design flow

## Floorplan Execution and Core Area Generation

command used run_floorplan

## <img width="1920" height="892" alt="Screenshot from 2026-12-14 13-42-34" src="https://github.com/user-attachments/assets/ab6ed28d-c401-4f8a-8f89-0a9831e1c7b9" />
#

The floorplanning stage was executed successfully. OpenLANE calculated the die area and core area of the picorv32a design and generated the floorplan information. The output also shows the core width and core height that will be used during placement and routing.

#

Floorplan Calculations

Die Area Dimensions

- Width = 660.685 μm
- Height = 671.405 μm

Core Area Dimensions

- Width = 649.52 μm
- Height = 647.36 μm
- 
Aspect Ratio

Aspect Ratio = Core Height / Core Width

= 647.36 / 649.52
= 0.997

Since the aspect ratio is close to 1, the floorplan is nearly square.

Core Area

Core Area = Width × Height

= 649.52 × 647.36
= 420,371.15 μm²
## Power Distribution Network (PDN) Generation

## <img width="1920" height="892" alt="Screenshot from 2026-12-14 13-41-08" src="https://github.com/user-attachments/assets/8fe61064-22f5-4471-b96b-b6b5ed101b57" />
#
During floorplanning, OpenLANE generated the Power Distribution Network (PDN) for the design. The log shows the creation of VDD and GND power grids and successful establishment of PDN connections. This network is responsible for delivering stable power throughout the chip

## Generated Floorplan DEF File

## <img width="1920" height="892" alt="Screenshot from 2026-12-14 14-01-52" src="https://github.com/user-attachments/assets/2d70c5f8-bdcb-4250-a3bd-94225c80c34c" />
#

The generated picorv32a.floorplan.def file was examined after floorplanning. This file contains floorplan details such as die dimensions, row definitions, placement information, and layout constraints required for subsequent design stages.

## Floorplan Visualization in Magic

##

#

The generated `picorv32a.floorplan.def` file was loaded into the Magic layout tool for visualization. The top-level floorplan view shows the overall chip layout, including the floorplan boundaries and placement rows created during the floorplanning stage. This view provides an overview of the physical organization of the design before cell placement and routing are performed.
