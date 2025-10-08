## Uprange Power (Cosmo at Cecil MCC)

**Wall Power at Cecil MCC**

- 120V AC from building power

**Cosmo Internal Power Supply**

- Takes 120V AC input  
- Converts to multiple DC voltages:  
  - **5V DC**: USB Powered Monitor, Fans  
  - **12V DC**: Router, Large Monitor  
  - **24V DC**: PoE port for Ubiquiti wireless equipment

**Cosmo Laptop**

- Separate power cable  
- Standard AC adapter

## Downrange Power (Wanda at Test Stand)

**Primary Power Source**

- Generator provides 120V AC  
- Required for remote operations where grid power unavailable

**Power Conversion Chain**

- **120V AC → 12V DC DIN-Rail Power Supply**  
  - **Type**: Industrial switching power supply  
  - **Mounting**: DIN-rail mount for vibration resistance  
  - **Output**: 12V DC (5A-10A capacity typical)  
  - **Features**:  
    - Thermal protection with indicator  
    - Overload/short circuit protection  
    - Voltage adjustment dial (blue)  
    - Status LED indicator  
  - **Powers**:  
    - Raspberry Pi (via voltage regulation)  
    - Relay board coils  
    - DAQ system (ADS1256 and associated circuitry)  
    - Additional control electronics

**Distribution Components**

- **Relay/Contactor Module**: High-power switching for system isolation  
- **Terminal Blocks**: Industrial screw terminals with proper grounding  
- **Overcurrent Protection**: Fuses or circuit breakers for safety  
- **Grounding**: Yellow/green terminals for chassis and earth ground

**Solenoid Valve Power**

- Wanda solenoids are actuated with 12V (pneumatically powered)  
- Powered from same 12V supply as control systems  
- Individual relay switching for each valve

**Network Equipment Power**

- 24V PoE for Ubiquiti wireless equipment  
- Powered from downrange power system  
- Separate power rail from 12V control systems

**Camera System Power**

- PoE switch powers all IP cameras  
- Connected to generator power  
- Eliminates need for individual camera power supplies