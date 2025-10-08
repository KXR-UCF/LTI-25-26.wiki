## Wireless Infrastructure

**Technology**: Ubiquiti point-to-point wireless system

**Configuration:**

- Point-to-multipoint setup with elevated mounting  
- 5GHz wireless (WISP-grade equipment)  
- Range: 4,400+ feet operational distance  
- Similar to rural internet service equipment

**Mounting Requirements:**

- **Height Clearance**: 21 feet minimum at current distance  
- **Reason**: Fresnel zone clearance (wireless "flashlight beam" effect)  
- **Previous Setup**: Only needed 10 ft height at 1,800 ft distance  
- **Physics**: As distance increases, required height increases to maintain line-of-sight

**Physical Setup:**

- Cosmo side: Dish antenna on tripod  
- Wanda side: Tower-mounted omni-directional antenna on old control tower  
- Power via PoE from ground-level equipment

**Network Architecture:**

- Same subnet operation (DHCP-based)  
- Ethernet-equivalent performance over wireless  
- Functions as long-range ethernet cable

## Data Flow Architecture

![](https://github.com/KXR-UCF/LTI-25/wiki/Images/DataFlowDiagram.png)

### Valve Control Flow

Operator → Physical Switch → ESP32 → Socket Client → TCP → 

Socket Server → GPIO → Relay → Solenoid Valve

1. **Command Input**: Operator uses web interface or physical switches  
2. **Command Transmission**: TCP socket sends commands to Wanda  
3. **Hardware Control**: GPIO pins activate relay drivers  
4. **Valve Actuation**: Relays control solenoid valves on propellant systems

### Sensor Data Flow

Sensor → Custom PCB → ADS1256 → Wanda Pi → QuestDB → 

Backend Server → WebSocket → Frontend

1. **Sensor Reading**: ADS1256 chips sample analog sensors at 30,000 SPS (capable)  
2. **Data Processing**: Raspberry Pi applies calibration and scaling  
3. **Database Storage**: QuestDB receives timestamped telemetry data  
4. **Backend Polling**: Node.js server queries QuestDB at 60Hz  
5. **Real-Time Streaming**: WebSocket broadcasts updates to frontend  
6. **Visualization**: React charts display live data to operators
