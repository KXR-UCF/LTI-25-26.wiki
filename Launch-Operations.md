## Ground Testing Configuration

**Wanda Components:**

- Raspberry Pi with ADS1256 ADCs  
- External relay driver board  
- GPIO-controlled valve actuation  
- QuestDB database logging  
- Wired connections to test stand hardware

**Cosmo Components:**

- Full operator control station  
- Physical control board backup  
- WebSocket data streaming  
- React/Grafana visualization

## Launch Configuration

### What Stays the Same

**Ground Side (Cosmo):**

- All Cosmo hardware and software unchanged  
- Same control interface and displays  
- Same relay control architecture  
- Same data visualization  
- Camera system operational  
- Wireless communication infrastructure

**Wanda Location:**

- Relocated from test stand to launch rail  
- Wireless equipment mounted on launch rail (built from truss)  
- Same power and network setup

#### What Changes {#what-changes}

**Removed Components:**

- ADS1256 ADC hardware (sensors are on rocket, not stationary stand)  
- Direct wired connections to sensors

**Added Components:**

*Flight Computer*: Takes over from Raspberry Pi for motor control

- Previous design: STM32-based custom PCB  
- Future design: TBD by current project needs  
- Runs flight software for autonomous control

*Magnetic Quick Disconnect (MQD)*:

- Similar to MacBook MagSafe charger  
- Connects ground systems to rocket  
- Carries:  
  - Battery charging power  
  - Launch signal  
  - CAN bus communication  
- Disconnects automatically at liftoff

**Control Architecture Change:**

*Ground Testing*: Raspberry Pi directly controls valves via GPIO

*Launch*:

- Ground system sends commands via CAN bus to flight computer  
- Commands like "open fill valve," "ignite engine"  
- Flight computer executes commands  
- MQD disconnects at launch  
- Rocket operates autonomously from that point

## Two Launch Paradigms

**Option 1: Flight Computer Control (Complex Motors)**

- Used for throttling engines or complex sequences  
- CAN bus communication to flight computer  
- Flight computer manages all propulsion control  
- Ground station sends high-level commands

**Option 2: External Control (Simple Motors)**

- Used for basic solid motors or simple liquids  
- Direct relay control from ground  
- Fire command comes from external relay  
- No onboard flight computer needed  
- Simpler, used for initial test flights

## Telemetry During Launch

- Depends on rocket design (currently undefined)  
- Historical approach: Separate RF telemetry system  
- Previous system used custom radio downlink  
- Will be determined based on specific rocket requirements
