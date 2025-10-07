![][image2]  
Mechanical/Plumbing side of Test Stand (Wanda).   
![][image3]

Electrical/Software side of Test Stand (Wanda).

**What the Test Stand Is:** The test stand is the physical/mechanical infrastructure located downrange at the test site. It consists of the structural frame, propellant plumbing, solenoid valves, and sensors \- essentially all the "hardware you can touch" that makes up the rocket testing apparatus.

**Relationship to Wanda:** The test stand is the physical system that Wanda (the electronic control system) actuates and monitors. Wanda's relays control the test stand's valves, and Wanda's ADCs read the test stand's sensors. Think of it as: Test Stand \= the mechanical body, Wanda \= the electronic brain.

## Test Stand Structure

**Engine Mount Assembly**

- Structural test stand frame (steel construction)  
- Engine mounting bracket with thrust vector alignment  
- Load cell integration for thrust measurement  
- Designed for rapid engine swap capability

**Propellant Feed Systems**

The test stand has two primary fluid systems:

### Nitrous Oxide (NOx) System

- **NOx Storage Tank** \- High-pressure vessel for oxidizer storage  
- **NOx Fill Valve** \- Controlled via Relay 1 (GPIO Pin 5\)  
  - Allows filling of propellant tanks from ground supply  
  - Remote actuation prevents personnel exposure during fill operations  
- **NOx Vent Valve** \- Controlled via Relay 2 (GPIO Pin 6\)  
  - Emergency pressure relief  
  - Pre-test purging capability  
  - Post-test system depressurization  
- **NOx Relief Valve** \- Controlled via Relay 3 (GPIO Pin 13\)  
  - Overpressure safety mechanism  
  - Automatically vents if pressure exceeds safe limits  
- **Feed Lines** \- Stainless steel hard lines and reinforced flex hoses  
- **Quick Disconnects** \- Enable rapid system reconfiguration

### Nitrogen Pressurant System

- **Nitrogen Storage** \- High-pressure bottles (typically 3000+ PSI)  
- **Pressure Regulators** \- Step down pressure for tank pressurization  
- **Nitrogen Fill Valve** \- Controlled via Relay 4 (GPIO Pin 16\)  
  - Pressurizes propellant tanks for engine operation  
  - Provides controlled flow rate during testing  
- **Nitrogen Vent Valve** \- Controlled via Relay 5 (GPIO Pin 19\)  
  - System depressurization  
  - Emergency pressure dump capability  
- **Check Valves** \- Prevent backflow into nitrogen supply  
- **Pressure Relief Devices** \- Hardware safety backups

## Ignition System

**Igniter Hardware**

- Pyrotechnic igniter or spark plug depending on propellant type  
- High-voltage ignition circuit (120V AC or spark plug/laser circuit)  
- Shielded wiring to prevent electromagnetic interference

**Control Relays**

- **Continuity Check** \- Relay 6 (GPIO Pin 20\)  
  - Verifies electrical connection to igniter  
  - Pre-fire safety check without delivering ignition voltage  
- **Fire Enable Key** \- Relay 7 (GPIO Pin 21\)  
  - Hardware safety interlock  
  - Must be enabled before fire command can execute  
- **Fire Trigger** \- Relay 8 (GPIO Pin 26\)  
  - Delivers ignition voltage/current to igniter  
  - Final step in firing sequence

## Instrumentation & Sensors

The test stand is instrumented with multiple sensor types for real-time monitoring:

### Load Cells

- **Type**: Strain gauge-based load cells  
- **Output**: Differential analog voltage (typically 0-20mV at full scale)  
- **Mounting**: Between engine mount and test stand structure  
- **Purpose**: Measures thrust force produced by engine  
- **Calibration**:  
  - Tare function averages several readings to establish zero point  
  - Known weight calibration for force scaling  
  - Typically 3 load cells to measure the thrust  
- **Connection**: ADS1256 ADC via custom PCB signal conditioning

### Pressure Transducers

![][image4]

- **Type**: Piezoresistive or strain gauge pressure sensors  
    
- **Output Configurations**:  
    
  **Millivolt Outputs (0-100mV typical)**  
    
  - Bridge output (in mV) scales with excitation voltage (mV/V)  
  - Signal is small, requiring regulated supply, short cable runs, and low-noise environments  
  - Minimal electronics make sensors compact, rugged, and able to handle harsh conditions  
  - **Best for**: Short distances, low noise environments, applications prioritizing robustness and small size


  **Voltage Outputs (0-5V, 0-10V, or 1-5V)**


  - Internal signal conditioning produces higher level output  
  - Less sensitive to supply variation and electrical noise than mV signals  
  - Cable lengths are moderate; good shielding and grounding improve performance  
  - **Best for**: Industrial settings with some electrical noise where simple, high-level analog input is available


  **Current Loop Output (4-20mA)**


  - Two-wire, loop-powered transmitter modulates current rather than voltage  
  - Signal highly resistant to electrical interference and voltage drop over long cables  
  - De-facto standard in process industries (0 mA to 20 mA exists but 4 mA to 20 mA is most common)  
  - **Best for**: Electrically noisy environments and long cable runs (hundreds of meters/over 1000 ft), especially in process control


  **Digital Outputs**


  - Communicate via protocols such as Modbus/RS-485, CAN, HART, I²C, or SPI  
  - Beyond pressure, report metadata (calibration, serial/asset info), log data, trigger alarms, and support remote configuration  
  - Transmission distance and topology depend on protocol and cabling  
  - **Best for**: Long distances, advanced diagnostics, multi-parameter data, and integration with modern controls/SCADA


- **Current System Configuration**:  
    
  - Using 4–20 mA current loop output for noise immunity over long cable runs and electrically noisy environments.  
    - **Wiring Diagram**:  
      - **PIN1 (Anode)**: Connected to **\+24 VDC power supply**  
      - **PIN2 (Cathode / Loop–)**: Runs through a **precision sense resistor** (e.g., 250 Ω, 0.1 %, 0.25 W) placed **near the ADS1256**, then to return  
      - **ADS1256 AIN+**: Connected to the **high side** of the sense resistor (loop– side)  
      - **ADS1256 AIN–**: Connected to the **low side** (return / analog ground)  
      - **Red Wire**: DC 24 V power supply  
      - **Green Wire**: 4–20 mA loop conductor (loop–) through sense resistor  
    - 2-wire configuration: Power and signal share the same two wires; the loop current is converted to a voltage (≈1–5 V) across the sense resistor for the ADC to measure.  
    - Add **RC filtering** and **TVS protection** at the ADC input, and ensure the voltage remains within the ADS1256’s **common-mode and absolute maximum ratings**.

    

- **Locations**:  
    
  - **PT1-PT6**: Line pressure monitoring at critical points  
  - Typical locations: NOx tank pressure, nitrogen supply pressure, combustion chamber pressure, injector manifold pressure


- **Purpose**: Monitor system pressures throughout test sequence  
- **Connection**: ADS1256 ADC via custom PCB signal conditioning

### Thermocouples

\`  
![][image5]

**How Thermocouples Work:** Thermocouples consist of two dissimilar metal wires joined at one end (hot junction/measurement point). When the hot junction is heated, it generates a small voltage due to the Seebeck effect. A reference temperature (cold junction) is measured separately, and the temperature difference creates a measurable voltage signal. The voltage-to-temperature relationship is unique for each thermocouple type.

**Common Thermocouple Types:**

| Type | Positive Wire | Negative Wire | Voltage Range | Temp Range | Color Code | Applications |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **K** | Chromel (Ni-Cr) | Alumel (Ni-Al) | 0-54.8 mV | \-200°C to 1350°C | Yellow (+) / Red (-) | General purpose, wide range |
| **J** | Iron | Constantan (Cu-Ni) | 0-69.5 mV | \-40°C to 750°C | White (+) / Red (-) | Reducing atmospheres |
| **T** | Copper | Constantan | \-5.6 to 20.9 mV | \-200°C to 350°C | Blue (+) / Red (-) | Low temp, oxidizing |
| **E** | Chromel | Constantan | \-8.8 to 76.4 mV | \-200°C to 900°C | Purple (+) / Red (-) | Highest sensitivity |
| **N** | Nicrosil | Nisil | 0-47.5 mV | \-200°C to 1300°C | Orange (+) / Red (-) | High temp stability |
| **S** | Platinum-10% Rhodium | Platinum | 0-18.7 mV | 0°C to 1750°C | Black (+) / Red (-) | Very high temp, noble metal |
| **R** | Platinum-13% Rhodium | Platinum | 0-21.1 mV | 0°C to 1750°C | Black (+) / Red (-) | Very high temp, noble metal |
| **B** | Platinum-30% Rhodium | Platinum-6% Rhodium | 0-13.8 mV | 200°C to 1820°C | Gray (+) / Red (-) | Highest temp applications |

**Current System Configuration:**

- **Types Used**: J-type and K-type (depending on temperature range requirements)  
- **Output**: Millivolt signals (typically 0-50mV range, requires amplification)  
- **Signal Processing**:  
  - Small voltage signals need amplification before ADC  
  - Cold junction compensation required for accurate readings  
  - Temperature calculated from voltage using standard thermocouple tables

**Locations**:

- Combustion chamber wall temperature  
- Nozzle throat temperature  
- Propellant line temperatures

**Purpose**: Thermal monitoring for safety and performance analysis

**Connection**: Either ADS1256 ADC (with amplification) or dedicated microcontroller with cold junction compensation

**Wire Color Coding Standard:**

- K-type: Yellow (+) / Red (-)  
- J-type: White (+) / Red (-)  
- Note: Red wire is always negative across all types  
- Positive wire color identifies the thermocouple type

## Plumbing & Flow Control

### Example

![][image6]

P\&ID (Piping & Instrumentation Diagram) Example: This diagram shows a typical liquid rocket propulsion system layout. P\&IDs use standard symbols to represent:

**Symbol Legend:**

- Triangular symbols: Remote-controlled valves (solenoids)  
- Bow-tie symbols: Manual valves  
- Circle symbols: Pressure transducers/gauges  
- Rectangles: Tanks and vessels  
- Lines: Plumbing connections

The test stand uses similar P\&ID documentation to map out propellant flow paths, valve locations, and instrumentation placement.

**Hard Lines**

- Stainless steel tubing for high-pressure sections  
- AN fittings for reliability and leak prevention  
- Properly sized for flow rates and pressure drops

**Flexible Lines**

- Reinforced high-pressure hoses  
- PTFE inner liner for propellant compatibility  
- Stainless steel braiding for pressure containment

**Valves**

![][image7]

- Solenoid valves: Electrically actuated, controlled by relay board  
- 12V pneumatic-powered solenoids for high flow rates  
- Manual ball valves: Operator-set configuration before test

**Safety Features**

- Burst discs: Mechanical overpressure protection  
- Check valves: Prevent reverse flow  
- Pressure relief valves: Hardware backup to software control  
- Physical barriers: Blast shields and containment

## Power Distribution

**Test Stand Power**

- Generator provides 120V AC power downrange  
- 12V DC power brick powers Raspberry Pi, relays, and DAQ  
- 24V PoE for Ubiquiti wireless equipment  
- Separate ignition power circuit for safety isolation