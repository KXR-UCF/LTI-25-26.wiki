## Startup Sequence {#startup-sequence}

**Cosmo (Ground Station)**

1. Power on laptop and monitors  
2. Verify Ubiquiti wireless link status  
3. Start backend WebSocket server (server.js on port 8080\)  
4. Launch frontend UI (port 3000\)  
5. Verify socket client connection to ESP32 control board  
6. Open Grafana dashboard (optional, port 3000\)  
7. Access camera feeds via Frigate web interface

**Wanda (Test Stand)**

1. Power on generator  
2. Verify Raspberry Pi boot and network connectivity  
3. Start ADS1256 sensor handler (sensorHandler.py)  
4. Launch socket server (socket\_server.py on port 9600\)  
5. Verify QuestDB is running and accepting data  
6. Confirm all relays in OFF state (default)  
7. Check camera system is streaming

**System Verification**

1. Verify wireless link quality and latency  
2. Test each relay individually (dry cycle without propellant)  
3. Verify sensor readings (ambient pressure, zero thrust)  
4. Perform continuity check on igniter  
5. Confirm camera coverage of test stand  
6. Verify abort command functionality

## Shutdown Sequence {#shutdown-sequence}

**Post-Test Shutdown**

1. Close all propellant valves  
2. Vent all pressurized systems  
3. Disable fire enable key  
4. Stop data recording  
5. Export test data from QuestDB  
6. Verify all relays returned to OFF state

**System Shutdown**

1. Shut down frontend applications  
2. Stop backend WebSocket server  
3. Close socket client connection  
4. On Wanda: GPIO cleanup (ensures all relays OFF)  
5. Stop QuestDB service  
6. Safe Raspberry Pi shutdown  
7. Power down generator (after electronics off)
