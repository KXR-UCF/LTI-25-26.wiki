Wanda is the embedded electronics and software system located on the [test stand](https://github.com/KXR-UCF/LTI-25/wiki/Test-Stand-&-Mechanical-Components). While the [test stand](https://github.com/KXR-UCF/LTI-25/wiki/Test-Stand-&-Mechanical-Components) provides the mechanical hardware (valves, plumbing, sensors), Wanda provides the electronic control and data acquisition systems that make remote operation possible.

<img width="489" height="363" alt="image" src="https://github.com/user-attachments/assets/f9486ad7-6e5c-4312-b494-43e8e605d661" />

**Data Processing**: Converts raw ADC values to engineering units  
**Data Transmission**: Stores data in [QuestDB](#questdb) and sends sensor data back to [Cosmo](https://github.com/KXR-UCF/LTI-25/wiki/Cosmo-Subsystem)   
**Command Reception**: Listens for valve commands from [Cosmo](https://github.com/KXR-UCF/LTI-25/wiki/Cosmo-Subsystem)  
**Actuator Control**: Activates GPIO pins to control [relay board](#BEVRLink-8-Channel-Relay-HAT)  

## Hardware Components 
### Raspberry Pi 5:
Main computer running Linux
- Connected to [KXR AD1256 Pi Hat](#KXR-ADS1256-Pi-Hat) and [BEVRLink 8 Channel Relay HAT](#BEVRLink-8-Channel-Relay-HAT)
- Hosts [QuestDB](#questdb) database for data acquisition using [docker](https://en.wikipedia.org/wiki/Docker_(software))

Image:  
![](https://github.com/KXR-UCF/LTI-25/wiki/Images/Pi4_TOP.png)

### KXR ADS1256 Pi Hat
Design Documentation available [here](https://github.com/KXR-UCF/LTI-25/tree/main/Wanda/ADC/Pi%20Hat)
- Interfaces up to four sensors with the Raspberry Pi
- Uses a HiLetgo [ADS1256](#ads1256-24-bit-adc) breakout board
    - The [ADS1256](#ads1256-24-bit-adc) is used to convert the analog inputs from the sensors into digital inputs the Pi can read
- Up to 2 hats can be stacked per raspberry pi

Images:  
- Front:  
<img width="640px" src="https://github.com/KXR-UCF/LTI-25/blob/main/Wanda/ADC/Pi%20Hat/images/PCB_front.jpg"></img>

- Back:  
<img width="640px" src="https://github.com/KXR-UCF/LTI-25/blob/main/Wanda/ADC/Pi%20Hat/images/PCB_back.jpg"></img>

#### ADS1256 24-bit ADC: 
Datasheet and chip information available [here](https://www.ti.com/product/ADS1256)  
- High-precision analog-to-digital converter  
- 8-single channel inputs (configured for 4 differential channels)
- SPI communication interface 
- Configurable gain (1x to 64x) 
- Configurable sampling rates (5 to 30,000 SPS) 
- In differential mode, returns values from 0x000000 to 0x7fffff
    - To get voltage multiply by 5.0/0x7fffff  

| Sensor Type         | Output                                | Measures      | Connection             |
|---------------------|---------------------------------------|---------------|------------------------|
| [Load Cell](github.com/KXR-UCF/LTI-25/wiki/Instrumentation-&-Sensors#load-cells)           | Analog (differential)                 | Thrust/Force  | ADS1256 via Custom PCB | 
| [Pressure Transducer](https://github.com/KXR-UCF/LTI-25/wiki/Instrumentation-&-Sensors#pressure-transducers) | Analog (differential or current loop) | Line Pressure | ADS1256 via Custom PCB |
| [Thermocouple](https://github.com/KXR-UCF/LTI-25/wiki/Instrumentation-&-Sensors#thermocouples)        | Analog (amplified)                    | Temperature   | ADS1256 or MCU Custom  |

### BEVRLink 8 Channel Relay HAT
Datasheet available [here](https://m.media-amazon.com/images/I/91LyoshYOlL.pdf?ref=dp_product_quick_view)
- 8 GPIO-controlled relay outputs: 
    - NOx Fill/Vent/Relief Nitrogen 
    - Fill/Vent Continuity/Fire 
    - Enable/Fire 
- Controls high-power solenoid valves 
- Relays are remotely controlled switches 
    - This allows for the pi to switch on and off higher voltage lines  

Image:  
![](https://github.com/KXR-UCF/LTI-25/wiki/Images/BevrLinkRelayHat_TOP.png)

## Software Components
### ADS1256 Module 
File: [ADS1256.py](https://github.com/KXR-UCF/LTI-25/blob/main/Wanda/ADC/ADS1256.py) 
- Low-level SPI communication with ADC chips Channel reading and configuration management 
- Support for multiple ADC configurations 

### ADC Manager 
File: [adcmanager.py](https://github.com/KXR-UCF/LTI-25/blob/main/Wanda/ADC/adcmanager.py) 
- Manages multiple KXR ADS1256 Pi Hats
- Configuration-driven sensor mapping via config.yaml 
- Converts raw ADC values to engineering units 
- [Load cell](github.com/KXR-UCF/LTI-25/wiki/Instrumentation-&-Sensors#load-cells) tare calibration (averages multiple readings) 

### Controller Socket Server 
File: [controllerSocketServer.py](https://github.com/KXR-UCF/LTI-25/blob/main/Wanda/Controls/controllerSocketServer.py)
- TCP server listens on port 9600
- Receives control commands from [Cosmo](https://github.com/KXR-UCF/LTI-25/wiki/Cosmo-Subsystem) 
- Translates commands to GPIO relay actuation 
- GPIO cleanup on shutdown (all relays set to OFF state) 
- Relays command to worker pis
- Relays are mapped to switches in [config.yaml](https://github.com/KXR-UCF/LTI-25/blob/main/Wanda/Controls/config.yaml)
- The config file can be overwritten in [overrideCMD.py](https://github.com/KXR-UCF/LTI-25/blob/main/Wanda/Controls/overrideCMD.py) to support one switch firing multiple relays at different times.

### Worker Socket Server
File: [workerSocketClient.py](https://github.com/KXR-UCF/LTI-25/blob/main/Wanda/Controls/workerSocketClient.py)
- Receives commands from controller Pi
- Controls relays

### QuestDB
- Time-series database for telemetry storage 
- High-frequency data ingestion: 30,000+ samples per second capable
- Partitioned daily storage for efficient queries 
- Ports:
    - 9000: Rest API, Web Console
    - 9009: InfluxDB Line Protocol (ILP)
    - 8812: Postgres Wire Protocol (PGWire)
    - 9003: Min health server

#### Python Integration 
File: [dataingestion.py](https://github.com/KXR-UCF/LTI-25/blob/main/Wanda/dataingestion.py)
- Continuously samples analog sensors via ADS1256 
- Ingests data at 120 rows of data per second 