# About
Wanda is the embedded electronics and software system located on the test stand. While the test stand provides the mechanical hardware (valves, plumbing, sensors), Wanda provides the electronic control and data acquisition systems that make remote operation possible.

**Data Processing**: Converts raw ADC values to engineering units  
**Data Transmission**: Stores data in QuestDB and sends sensor data back to Cosmo   
**Command Reception**: Listens for valve commands from Cosmo  
**Actuator Control**: Activates GPIO pins to control relay board  

# Hardware Components 
### Raspberry Pi 5:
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
- Attached to KXR ADS1256 Pi Hat
    - Routes ADS1256 to sensors and the Pi pins
    - Stackable up to 2 hats per Pi
- In differential mode, returns values from 0x000000 to 0x7fffff
    - To get voltage multiply by 5.0/0x7fffff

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
- Manages multiple KXR ADS1256 Pi Hats
- Configuration-driven sensor mapping via config.yaml 
- Converts raw ADC values to engineering units 
- Load cell tare calibration (averages 100 readings) and scaling 

### Socket Server ([socket_server.py](https://github.com/KXR-UCF/LTI-25/blob/main/sockets/socket_server.py)) 
- TCP server listens on the configured Wanda socket address — see Config Appendix 
- Receives control commands from Cosmo 
- Translates commands to GPIO relay actuation 
- GPIO cleanup on shutdown (all relays set to OFF state) 

### QuestDB
- Time-series database for telemetry storage 
- High-frequency data ingestion: 30,000+ samples per second capable
- Partitioned daily storage for efficient queries 
- Ports:
    - 9000: Rest API, Web Console
    - 9009: InfluxDB Line Protocol (ILP)
    - 8812: Postgres Wire Protocol (PGWire)
    - 9003: Min health server

#### Python Integration ([questdbTest.py](https://github.com/KXR-UCF/LTI-25/blob/main/QuestDB/questdbTest.py) (To be changed))
- Continuously samples analog sensors via ADS1256 
- Ingests data at 60 samples per second 