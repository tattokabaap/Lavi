<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/6c636951-1370-4c37-80e6-604afdba835b" />
Cyberboard V2
Cyberboard V2
A Raspberry Pi Pico-sized STM32 development board with Bluetooth, battery support, IMU and a barometer!
KiCad STM32

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7dec6f26-c7ec-46b0-bf90-7e099d798510" />

Key Features • PCB • Credits • License

Cyberboard Banner

⚠️ Looking for V1? The first version of the Cyberboard is available in the v1 branch, but be warned: it doesn't work. V2 is a complete redesign with proper functionality.

Key Features
STM32WB55CG microcontroller with Bluetooth support
Raspberry Pi Pico form factor for compatibility
IMU and Barometer - ICM-42688 (6-axis) and BMP580 pressure sensor for environmental/motion sensing
Battery charging with BQ24072RGTR IC and solder pad for 1S LiPo
Buck-Boost converter (TPS631000) for efficient power management
Multiple Status LEDs for visual feedback
USB-C connectivity
Ceramic Bluetooth antenna with impedance matching
SWD test points on the bottom for easy programming
4-layer PCB design with optimized RF layout and routing
Panelized design for cost-effective manufacturing
PCB
Designed in KiCad with attention to RF design, power management, and sensor integration. The board features a 4-layer stackup (SIG/GND/PWR/SIG) with optimized routing for the Bluetooth antenna and sensitive analog signals.

Schematic
<img width="4960" height="3507" alt="image" src="https://github.com/user-attachments/assets/6d752556-e1ab-4bbd-a296-e8a9387c7942" />


PCB Layers
The 4-layer stackup (SIG/GND/PWR/SIG) provides optimal signal integrity and power distribution:

Layer 1 (Signal):
<img width="1058" height="432" alt="image" src="https://github.com/user-attachments/assets/25b9d4b9-7ba5-486a-ae22-591eb27982e3" />

PCB Layer 1

Layer 2 (Ground):
<img width="1054" height="427" alt="image" src="https://github.com/user-attachments/assets/45cba7e1-6a5c-4792-8d16-614622e51358" />

PCB Layer 2

Layer 3 (Power):
<img width="1052" height="435" alt="image" src="https://github.com/user-attachments/assets/a16c165b-5aa8-42a4-9699-4d8765c49c3f" />

PCB Layer 3

Layer 4 (Signal):
<img width="1054" height="431" alt="image" src="https://github.com/user-attachments/assets/b6186fd8-7e19-4c29-9905-c96219ae8f95" />

PCB Layer 4

Front:
<img width="887" height="515" alt="image" src="https://github.com/user-attachments/assets/ca9b148d-23dc-4eba-ba89-7b602bd6985b" />

Back:
<img width="835" height="495" alt="image" src="https://github.com/user-attachments/assets/9cdcb256-7238-492b-8ada-f2a2eed52805" />

PCB Back

JLCPCB Order
<img width="1569" height="700" alt="image" src="https://github.com/user-attachments/assets/8d126a6e-4b81-43e3-9fb6-a71d7d489d3f" />

License
MIT
