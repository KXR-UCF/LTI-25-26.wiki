The test stand is instrumented with multiple sensor types for real-time monitoring:

## Load Cells

- **Type**: Strain gauge-based load cells  
- **Output**: Differential analog voltage (typically 0-20mV at full scale)  
- **Mounting**: Between engine mount and test stand structure  
- **Purpose**: Measures thrust force produced by engine  
- **Calibration**:  
  - Tare function averages several readings to establish zero point  
  - Known weight calibration for force scaling  
  - Typically 3 load cells to measure the thrust  
- **Connection**: ADS1256 ADC via custom PCB signal conditioning

## Pressure Transducers

![](https://github.com/KXR-UCF/LTI-25/wiki/Images/PT-Diagram.png)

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

## Thermocouples

![](https://github.com/KXR-UCF/LTI-25/wiki/Images/ThermocoupleDiagram.png)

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