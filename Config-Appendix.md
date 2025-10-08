This section serves as the **single source of truth** for all network, GPIO, and polling configurations.  
Any changes to IPs, ports, or pin assignments must be reflected here.

## Network & Services {#network-&-services}

| Service | Host | Port | Protocol | Purpose |
| :---- | :---- | ----: | :---- | :---- |
| QuestDB PG Wire | Wanda | 8812 | TCP | Backend telemetry queries |
| QuestDB ILP | Wanda | 9009 | TCP | High-rate telemetry ingestion |
| QuestDB Web | Wanda | 9000 | HTTP | Admin console |
| Wanda Socket Server | Wanda | 9600 | TCP | Control commands from Cosmo |
| Cosmo WebSocket | Cosmo | 8080 | TCP | Real-time frontend streaming |
| Frontend UI | Cosmo | 3000 | HTTP | Operator interface |

**Note:** IP assignments (e.g., 192.168.x.x) and subnet configuration live in the network setup sheet.  
All services are on the same subnet using DHCP or static reservations.

---

## GPIO → Relay Table (BCM Numbering) {#gpio-→-relay-table-(bcm-numbering)}

| Relay | BCM Pin | Function | Fail-safe |
| ----: | ----: | :---- | :---- |
| 1 | 5 | NOx Fill | OFF |
| 2 | 6 | NOx Vent | OFF |
| 3 | 13 | NOx Relief | OFF |
| 4 | 16 | N₂ Fill | OFF |
| 5 | 19 | N₂ Vent | OFF |
| 6 | 20 | Continuity Check | OFF |
| 7 | 21 | Fire Enable | OFF |
| 8 | 26 | Fire Trigger | OFF |

Pin numbering uses **BCM** (Broadcom) indices. If using BOARD numbering, consult the Pi header diagram.  
All outputs are **fail-OFF**: on process exit or E-stop, GPIOs de-energize and valves close.

---

## Polling Rates {#polling-rates}

| Subsystem | Rate / Interval | Notes |
| :---- | :---- | :---- |
| QuestDB Polling | \~60 Hz (16.7 ms) | Cosmo backend polls Wanda QuestDB over PG wire |
| ADC Sampling | Configurable, up to 30 kSPS | Actual per-channel SPS defined in ADC config |
