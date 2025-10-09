![](https://github.com/KXR-UCF/LTI-25/wiki/Images/WandaStandPlumbing.png)  
Mechanical/Plumbing side of Test Stand (Wanda).   

![](https://github.com/KXR-UCF/LTI-25/wiki/Images/WandaStandElectrical.png)  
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

## Plumbing & Flow Control

### Example

![](https://github.com/KXR-UCF/LTI-25/wiki/Images/P&ID-Example.png)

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

![](https://github.com/KXR-UCF/LTI-25/wiki/Images/ValvesImage.png)

- Solenoid valves: Electrically actuated, controlled by relay board  
- 12V pneumatic-powered solenoids for high flow rates  
- Manual ball valves: Operator-set configuration before test

**Safety Features**

- Burst discs: Mechanical overpressure protection  
- Check valves: Prevent reverse flow  
- Pressure relief valves: Hardware backup to software control 
   - RV1 Series: Low pressure (10-250 psig)
   - RV2 Series: High pressure (225-6000 psig)
   - Spring-loaded mechanical operation
   - Automatically vents at setpoint 
   - [Technical Datasheet: Hy-Lok RV Series (PDF)](https://dpk3n3gg92jwt.cloudfront.net/domains/hylok/pdf/RV-Series.pdf)
- Physical barriers: Blast shields and containment

## Power Distribution

**Test Stand Power**

- Generator provides 120V AC power downrange  
- 12V DC power brick powers Raspberry Pi, relays, and DAQ  
- 24V PoE for Ubiquiti wireless equipment  
- Separate ignition power circuit for safety isolation