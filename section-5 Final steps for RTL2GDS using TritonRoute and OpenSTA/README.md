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



