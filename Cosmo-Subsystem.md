 ![](https://github.com/KXR-UCF/LTI-25/wiki/Images/Cosmo_FRONT.png)

Cosmo is the operator control station housing the interface for the entire system.

### Role

- Manage wireless link to Wanda subsystem  
- Convert operator inputs into control signals  
- Display real-time sensor data and system status  
- Provide emergency controls and system monitoring

## Hardware Components

**Laptop/Computer**: Runs control software and user interface

- **Model**: Dell Latitude 7490  
- **Processor**: Intel Core i5-8350U @ 1.70GHz (8 cores)  
- **Memory**: 15.5 GB RAM  
- **Operating System**: Debian GNU/Linux 12  
- **Desktop Environment**: KDE Plasma 5.27.5  
- **Kernel**: 6.1.0-34-amd64 (64-bit)  
- **Graphics**: Mesa Intel UHD Graphics 620  
- **Display**: Built-in display plus dual external monitors  
- **Storage**: SSD for fast boot and application performance  
- **Connectivity**: Gigabit Ethernet, USB 3.0, USB-C

**Physical Control Board**: Hardware switches and indicators

![](https://github.com/KXR-UCF/LTI-25/wiki/Images/CosmoSwitches_TOP.png)  
ESP32-based control panel with 10 covered toggle switches, status displays, momentary buttons, and emergency stop

![](https://github.com/KXR-UCF/LTI-25/wiki/Images/CosmoSwitches_BOTTOM.png)

![](https://github.com/KXR-UCF/LTI-25/wiki/Images/CosmoSwitchesPCB.png)

- ESP32-based microcontroller  
- 10 covered toggle switches for valve control  
- 5 covered buttons  
- Dedicated Arm/Fire Key  
- Status indicators  
- Serial-over-USB communication (9600 baud to /dev/ttyACM0)  
- Hardware backup control path independent of web UI

**Wireless Point-to-Point Radio**: Ubiquiti equipment for long-range communication

**Router**: Local network infrastructure

![](https://github.com/KXR-UCF/LTI-25/wiki/Images/CosmoRouter.png)

**Power System (Uprange at Cecil MCC)**

- Wall power at Cecil MCC  
- Cosmo takes 120V AC, has internal 5/12/24V DC supply:  
  - **5V**: USB Powered Monitor, Fans  
  - **12V**: Router, Large Monitor  
  - **24V**: PoE port for Ubiquiti  
- Cosmo laptop power cable

## Software Components

**Socket Client (socket\_client.py)**

- Reads physical control board via USB serial  
- TCP client connection to Wanda's socket server (192.168.1.9:9600)  
- Command translation and transmission  
- Hardware control backup path

**Frontend Application (page.tsx)**

- React-based web interface  
- Real-time data visualization using Recharts  
- Live telemetry display (forces, pressures, temperatures)  
- Control interface with safety interlocks  
- WebSocket client for real-time updates (ws://localhost:8080)

**Backend Server (server.js)**

- Node.js WebSocket server running on Cosmo   
- Polls QuestDB on Wanda over network via PostgreSQL protocol   
- Broadcasts telemetry updates to all connected frontend clients

**Frontend Application** 

Unified React application with two UI modes accessible via toggle switch

- Connected to WebSocket backend  
- Real-time line charts showing last 30 data points  
- Session data export capability  
    
1. **Solid-UI Mode**  
     
   - React \+ Recharts for live data visualization  
   - Displays: 3 load cells, 1 pressure transducer (PT1), temperature sensors  
   - Controls: 3 switches (continuity test, launch key, abort)  
   - Used for solid motor testing

   

2. **Liquid-UI Mode**  
     
   - React \+ Recharts visualization  
   - Displays: 3 load cells, 6 pressure transducers, weight cell, 2 thermocouples  
   - Controls: 8 switches (NOX fill/vent/relief, Nitrogen fill/vent, continuity, launch key, abort)  
   - Used for liquid motor testing

**Grafana Dashboard**

- Alternative visualization interface  
- Historical data analysis  
- Custom dashboard creation

## How Cosmo Works

1. **Command Input**: Operators interact via web UI or physical control board switches  
2. **Command Processing**: Socket client reads serial data from ESP32 control board  
3. **Command Transmission**: TCP client sends commands to Wanda's socket server  
4. **Data Reception**: Backend server polls QuestDB on Wanda   
5. **Data Broadcasting**: WebSocket server pushes updates to all connected frontends  
6. **Visualization**: React frontends render live charts and display current readings  
7. **Monitoring**: Operators view camera feeds and system status remotely
