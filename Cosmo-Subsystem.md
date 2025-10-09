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

* 10 toggle switches with red hinged safety covers
* Top row (5 switches): NOx Fill, NOx Vent, NOx Relief, Nitrogen Fill, Nitrogen Vent
* Bottom row (5 switches): Continuity Check, Fire Enable Key, Fire Trigger, Reserved/Abort, Reserved
* 5 blue backlit LCD status displays positioned in center between switch rows
* Each display shows real-time valve status (OPEN/CLOSED/ERROR/ARMED)
* 5 blue illuminated momentary push buttons (top row)
* Large red mushroom emergency stop button (right side, twist-to-release)
* Rotary control or key switch (left side)
* Two circular indicators/meters (right side)
* Wooden panel with cutouts for all controls and displays
* Labels identifying each switch function
* Safety covers require deliberate two-hand operation


![](https://github.com/KXR-UCF/LTI-25/wiki/Images/CosmoSwitches_BOTTOM.png)

![](https://github.com/KXR-UCF/LTI-25/wiki/Images/CosmoSwitchesPCB.png)

* Custom PCB breakout board labeled "THE CRIMSON"
* 15 connection ports labeled PORT1-PORT15 and C1-C15
* Ports connect to front panel switches, buttons, and displays
* ESP32 microcontroller mounted on top of Crimson board
* ESP32 communicates via USB serial (9600 baud, /dev/ttyACM0) to laptop
* 5 custom green PCBs with integrated display modules
* Each display board serves two front-panel switches
* Display boards connect via multi-pin headers and ribbon cables
* Separate black controller board manages all display modules (left side)
* Display controller communicates with displays via I2C protocol
* All 5 display boards share same I2C bus (SDA/SCL pins)
* All displays show identical information due to shared I2C connection
* Display controller operates independently from ESP32
* White ribbon cables with colored conductors distribute I2C signals
* Twisted pair wiring connects switches and buttons to Crimson ports
* Spiral cable wrap for wire organization and strain relief
* Switching power supply with perforated metal housing (center-right)
* Power supply input: 120V AC from Pelican case
* Power supply outputs: 5V DC and 12V DC for electronics

**Wireless Point-to-Point Radio**: Ubiquiti equipment for long-range communication

**Router**: Local network infrastructure, underneath laptop 

![](https://github.com/KXR-UCF/LTI-25/wiki/Images/CosmoRouter.png)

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

