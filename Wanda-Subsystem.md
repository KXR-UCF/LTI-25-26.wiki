# About
Wanda is the embedded electronics and software module located on the test stand. While the test stand provides the mechanical hardware (valves, plumbing, sensors), Wanda provides the electronic control and data acquisition systems that make remote operation possible.

Data Processing: Converts raw ADC values to engineering units 
Data Transmission: Stores data in QuestDB and sends sensor data back to Cosmo 
Command Reception: Listens for valve commands from Cosmo 
Actuator Control: Activates GPIO pins to control relay board

# Hardware Components 
### Raspberry Pi 5 Model B: 
Main computer running Linux
- Connected to [KXR AD1256 Pi Hat](#ads1256-24-bit-adc) and [BEVRLink 8 Channel Relay HAT](#BEVRLink-8-Channel-Relay-HAT)
- Hosts QuestDB database for data acquisition using docker


### ADS1256 24-bit ADC: 
High-precision analog-to-digital converter 
- 8-single channel inputs (configured for 4 differential channels) 
- SPI communication interface 
- Configurable gain (1x to 64x) 
- Configurable sampling rates (5 to 30,000 SPS) 
- Sensors are powered from regulated rails (e.g., 24 V for 4–20 mA loops; 5/12 V as required). 
- The ADS1256 only measures inputs. Max safe input (after front-end) must remain within ADC common-mode and absolute maximum ratings. 
- Stackable up to 2 hats per Pi

| Sensor Type         | Output                                | Measures      | Connection             |
|---------------------|---------------------------------------|---------------|------------------------|
| Load Cell           | Analog (differential)                 | Thrust/Force  | ADS1256 via Custom PCB | 
| Pressure Transducer | Analog (differential or current loop) | Line Pressure | ADS1256 via Custom PCB |
| Thermocouple        | Analog (amplified)                    | Temperature   | ADS1256 or MCU Custom  |

### BEVRLink 8 Channel Relay HAT
- 8 GPIO-controlled relay outputs: 
    - NOx Fill/Vent/Relief Nitrogen 
    - Fill/Vent Continuity/Fire 
    - Enable/Fire 
- Controls high-power solenoid valves 
- Relays are remotely controlled switches 
    - This allows for the pi to switch on and off higher voltage lines

# Software Components
### ADS1256 Module ([ADS1256.py](https://github.com/KXR-UCF/LTI-25/blob/main/ADS1256/ADS1256.py)) 
- Low-level SPI communication with ADC chips Channel reading and configuration management 
- Hardware initialization and calibration 
- Support for multiple ADC configurations 

### ADC Manager ([adcmanager.py](https://github.com/KXR-UCF/LTI-25/blob/main/ADS1256/adcmanager.py)) 
- Manages multiple ADS1256 chips 
- Converts raw ADC values to engineering units 
- Formula: voltage = raw\_value \* 5.0 / 0x7fffff
- Load cell tare calibration (averages 100 readings) and scaling 
- Configuration-driven sensor mapping via config.yaml 

### Socket Server ([socket_server.py](https://github.com/KXR-UCF/LTI-25/blob/main/sockets/socket_server.py)) 
- TCP server listens on the configured Wanda socket address — see Config Appendix 
- Receives control commands from Cosmo 
- Translates commands to GPIO relay actuation 
- GPIO cleanup on shutdown (all relays set to OFF state) 

### QuestDB Integration 
- Time-series database for telemetry storage 
- High-frequency data ingestion: Currently 60 samples per second (30,000+ SPS capable) 
- Partitioned daily storage for efficient queries 
- For current QuestDB ports and protocols, see Config Appendix → Network & Services. 
- Continuously samples analog sensors via ADS1256 