<p align="center">
    <img width="320" height="320" alt="LTI_logo" src="https://github.com/KXR-UCF/LTI-25/wiki/Images/LTI_Logo.png" />  
</p>
<h1 align="center"> Launch & Test Infrastructure (LTI) </h1>

Launch & Test Infrastructure, as a collective whole, supports the development of liquid, solid, and hybrid propulsion projects.  
Remote operation is essential due to the explosive nature of rocket testing and regulatory requirements at airport testing locations.

## Supported Operations

- **Cold Flow Tests** \- Pressurized inert fluid (usually nitrogen or water) flowed through the system without ignition to validate plumbing integrity and valve timing without risk of fire.  
- **Static Fire Tests** \- Full propulsion system testing with ignition (valves, plumbing, combustion) while rocket remains stationary.  
- **[Launch Operations](https://github.com/KXR-UCF/LTI-25/wiki/Launch-Operations)** \- Future capability for actual rocket launches

## System Architecture

The Cosmo-Wanda is an embedded software system that enables engineers to safely test rocket engines by remotely controlling valves and monitoring live sensor data.

It consists of two primary electronic subsystems connected via wireless communication:

<img width="614" height="243" alt="image" src="https://github.com/user-attachments/assets/f95418cc-8995-4fb6-8365-937dfa024026" />

[COSMO](/KXR-UCF/LTI-25/wiki/Cosmo-Subsystem) (Ground Station) \<---\> [WANDA](/KXR-UCF/LTI-25/wiki/Wanda-Subsystem) (Downrange Electronics)

- 4,400+ feet apart via Ubiquiti point-to-point wireless

**[Cosmo](/KXR-UCF/LTI-25/wiki/Cosmo-Subsystem)** is located at the ground station with the operators, providing the user interface and command transmission.

**[Wanda](/KXR-UCF/LTI-25/wiki/Wanda-Subsystem)** is located downrange at the [test stand](https://github.com/KXR-UCF/LTI-25/wiki/Test-Stand-&-Mechanical-Components), providing electronic control of the [test stand's](https://github.com/KXR-UCF/LTI-25/wiki/Test-Stand-&-Mechanical-Components) mechanical systems (valves, igniters) and data acquisition from the [test stand's](https://github.com/KXR-UCF/LTI-25/wiki/Test-Stand-&-Mechanical-Components) sensors.

The **[Test Stand](https://github.com/KXR-UCF/LTI-25/wiki/Test-Stand-&-Mechanical-Components)** itself is the physical mechanical infrastructure (detailed in its own section) that [Wanda](/KXR-UCF/LTI-25/wiki/Wanda-Subsystem) controls and monitors.

# Glossary

**ADC (Analog-to-Digital Converter)**: Converts analog sensor signals to digital values for computer processing  

**CAN Bus**: Controller Area Network, digital communication protocol for embedded systems  

**DAQ (Data Acquisition)**: System for measuring and recording sensor data  

**GPIO (General Purpose Input/Output)**: Programmable pins on Raspberry Pi for controlling external devices  

**ILP (InfluxDB Line Protocol)**: Text-based format for writing data to time-series databases  

**MQD (Magnetic Quick Disconnect)**: Breakaway connector that separates at liftoff  

**NOx (Nitrous Oxide)**: Common oxidizer for hybrid and liquid rocket engines  

**PoE (Power over Ethernet)**: Technology to deliver power and data over single ethernet cable  

**Proxmox**: Open-source virtualization platform for running multiple VMs on one computer  

**PT (Pressure Transducer)**: Sensor that converts pressure into electrical signal  

**SPS (Samples Per Second)**: Measurement of data acquisition rate  

**TCP (Transmission Control Protocol)**: Reliable network communication protocol  

**WebSocket**: Protocol for real-time bidirectional communication between client and server

**ADS1256**: Texas Instruments 24-bit analog-to-digital converter with programmable gain amplifier and 8-channel input multiplexer. Provides high-resolution sensor data acquisition for [Wanda](/KXR-UCF/LTI-25/wiki/Wanda-Subsystem) subsystem.

**PGA (Programmable Gain Amplifier)**: Adjustable amplifier that increases small sensor signals (millivolts) to better utilize the full range of the ADC, improving measurement resolution.

**SPI (Serial Peripheral Interface)**: Synchronous serial communication protocol used by Raspberry Pi to communicate with ADS1256 ADC. Consists of clock (SCLK), data in (MOSI), data out (MISO), and chip select (CE) signals.