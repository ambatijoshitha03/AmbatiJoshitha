## Overview
Routing is a crucial stage in physical design where electrical connections are created between placed cells to establish complete signal paths. The routing process consists of global routing and detailed routing, where routing algorithms determine efficient paths while satisfying design rules and timing constraints. Modern routing tools employ techniques such as route guide generation, inter-guide connectivity, and topology optimization to minimize congestion and improve routing quality.

During routing, Design Rule Checks (DRC) ensure that wire width, spacing, pitch, and via-related constraints comply with manufacturing requirements. Detailed routing is performed using tools such as TritonRoute, which generate DRC-clean connections across multiple metal layers using both intra-layer and inter-layer routing strategies. After routing, parasitic extraction is carried out to determine the resistance and capacitance introduced by interconnects and vias. The extracted parasitic information is used for post-layout timing analysis, power estimation, and verification of the final routed design before tape-out.
## Maze Routing Using Lee's Algorithm
## <img width="910" height="457" alt="image" src="https://github.com/user-attachments/assets/93ae7cb8-eba8-4b21-85d5-c3666aa2d64d" />
Maze Routing, also known as Lee's Algorithm, is a path-finding technique used during routing to connect source and destination nodes while avoiding obstacles. The algorithm explores neighboring grid cells level by level until the target is reached and then traces back the shortest valid path. Routing tools use similar concepts during global and detailed routing stages to generate DRC-compliant interconnects while minimizing congestion, wire length, delay, and signal integrity issues.
## <img width="908" height="535" alt="image" src="https://github.com/user-attachments/assets/947dd83a-1df9-4c99-b364-0d11a1c8a309" />
## Design Rule Check (DRC) in Routing
## <img width="956" height="535" alt="image" src="https://github.com/user-attachments/assets/1975fefb-51b5-4a6a-8d1a-9155de1b6c16" />
## <img width="959" height="536" alt="image" src="https://github.com/user-attachments/assets/2088cff1-a947-45e4-b35b-a4ef0a2211e9" />
##  <img width="931" height="493" alt="image" src="https://github.com/user-attachments/assets/6e1d49b6-7962-4ede-a006-659b1db53dc6" />
Design Rule Checks (DRC) ensure that the routed layout complies with fabrication constraints and can be manufactured reliably. During routing, parameters such as wire width, wire spacing, wire pitch, via width, and via spacing must satisfy technology-specific rules. Modern routing tools continuously check these constraints to prevent shorts, opens, crosstalk, and manufacturability issues while maintaining timing and signal integrity.
## Parasitic Extraction
## <img width="957" height="503" alt="image" src="https://github.com/user-attachments/assets/06d115d8-1090-41bd-a0bc-ad05a145b629" />
Parasitic extraction is performed after routing to identify the resistance and capacitance introduced by interconnects, vias, and routing resources. These parasitic elements affect signal delay, power consumption, and overall circuit performance. The extracted information is typically stored in a SPEF file and is used for accurate post-layout timing analysis, signal integrity checks, and design optimization.

## TritonRoute in OpenROAD

## <img width="934" height="463" alt="image" src="https://github.com/user-attachments/assets/ca2477dc-69bf-4d5f-8109-2cf794b471b0" />
## <img width="958" height="433" alt="Screenshot 2026-12-16 192204" src="https://github.com/user-attachments/assets/89f2bed5-5c86-49a7-adce-e938326c2eba" />
## <img width="655" height="473" alt="image" src="https://github.com/user-attachments/assets/2938aa72-8bda-453b-b790-9013bb19e8ea" />
TritonRoute is the detailed routing engine used in the OpenROAD flow. It utilizes preprocessed route guides generated during global routing and ensures inter-guide connectivity while maintaining DRC compliance. Route guide preprocessing includes splitting, merging, and bridging operations to create efficient routing paths. The router supports intra-layer parallel routing and inter-layer sequential routing to achieve optimized and manufacturable interconnects.

## Lab:
## <img width="1306" height="771" alt="WhatsApp Image 2026-12-16 at 7 45 49 PM" src="https://github.com/user-attachments/assets/41dafe39-9650-46fd-b761-dce8cb32e161" />
## <img width="1323" height="798" alt="WhatsApp Image 2026-12-16 at 7 45 50 PM" src="https://github.com/user-attachments/assets/16eb56d8-eab3-456d-9e83-f14860cf5883" />
## <img width="1308" height="831" alt="WhatsApp Image 2026-12-16 at 7 50 29 PM" src="https://github.com/user-attachments/assets/c59f771a-12f7-42af-bd03-b94032bb41de" />
## <img width="1258" height="883" alt="WhatsApp Image 2026-12-16 at 7 50 30 PM (1)" src="https://github.com/user-attachments/assets/325888e1-702c-4a80-a497-01e8b94770db" />
## <img width="1302" height="769" alt="WhatsApp Image 2026-12-16 at 7 50 31 PM" src="https://github.com/user-attachments/assets/abad0b52-7d80-41d2-8e79-d3e3f20279f6" />
## <img width="1342" height="870" alt="WhatsApp Image 2026-12-16 at 7 50 30 PM" src="https://github.com/user-attachments/assets/0b880b6c-85ca-4cf9-babc-b356c3cd1585" />





