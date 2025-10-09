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