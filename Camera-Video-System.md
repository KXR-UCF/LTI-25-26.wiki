## About

Provides remote visual monitoring of test stand operations. Required because operators cannot be physically present during testing due to safety requirements at 4,400+ foot distance.

## Hardware Components

**Camera Equipment**

- 10+ IP security cameras (1080p resolution)  
- Wide-angle lenses for area coverage  
- Power-over-Ethernet (PoE) capability  
- Weatherproof enclosures for outdoor mounting

**Network Infrastructure**

- Large PoE network switch (powers cameras via ethernet)  
- Eliminates need for separate power cables to each camera  
- Centralized power and data distribution

**Computing Infrastructure**

- 3x tower computers running Proxmox virtualization  
- Each computer hosts multiple virtual machines  
- Frigate camera software running in VMs  
- Local hard drive storage in each computer for recording

## Software Components

- Hypervisor OS (similar to VMware ESXi, Hyper-V, VirtualBox)  
- Runs multiple VMs on single physical hardware  
- Benefits:  
  - Remote VM management and restart capability  
  - Configuration changes without physical access  
  - Resource efficiency (multiple services per computer)  
  - Easy addition of new services (radio infrastructure, web servers, etc.)

**Frigate Camera Software**

- Runs inside Proxmox VMs  
- Provides web-based camera viewing interface  
- Handles video streaming and recording  
- Accessible via IP addresses on local network

## Camera/Video Topology 
```
Cameras → PoE Switch → Proxmox Servers → Frigate VMs → Web Interface  

                ↓

        Ubiquiti Wireless Link

                ↓

        Cosmo Ground Station
```

## Future Expandability

## Operation

1. Cameras connect to PoE switch (power \+ data over single cable)  
2. Camera feeds stream to Frigate software in VMs  
3. Local recording to prevent network-intensive data transfer  
4. Web interface accessible from Cosmo control station  
5. Operators view live feeds on browser at local IP addresses

## Future Expandability

- Radio repeater control systems  
- Additional monitoring software  
- Windows-based applications (LabVIEW, etc.) via Windows VMs  
- Web servers for data presentation  
- Any other networked services needed downrange