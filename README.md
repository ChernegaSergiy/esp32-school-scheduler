# ESP32 Smart Bell

A flexible and reliable school bell automation system powered by ESP32. Features a web UI for schedule management, NTP time sync, OTA updates, and the ability to react to external alerts.

This project is designed to replace traditional, manual school bell systems with an intelligent, network-connected solution that is easy to manage and robust enough to handle critical events like civil defense alarms.

## Key Features

- **Web-Based Management:** An intuitive web interface for creating, editing, and managing complex bell schedules for every day of the week.
- **Flexible Scheduling:** Supports different event types (e.g., lesson start/end, custom events), configurable ring durations, and pre-lesson warning bells.
- **Alert Integration:** Monitors an external API for alerts (e.g., civil defense, weather warnings). On an active alert, it can pause the regular schedule and trigger a continuous alarm signal.
- **NTP Time Synchronization:** Automatically syncs its internal clock with an NTP server to ensure the schedule is always accurate.
- **OTA Firmware Updates:** Update the device firmware remotely over the Wi-Fi network without needing physical access.
- **Resilience & Reliability:**
  - On-board storage (NVRAM and filesystem) saves all configuration, ensuring recovery after a power outage.
  - Automatic retry logic with exponential backoff for network requests.
  - Graceful degradation mode if external services are unavailable.
  - Rollback mechanism for failed firmware updates.
- **Event Logging:** Keeps a rotating log of all events (bell rings, alerts, errors) accessible via the web UI for easy diagnostics.

## Architecture Overview

The system is centered around an ESP32 microcontroller that acts as the main controller. It serves a web interface, manages the schedule, and communicates with external services and the physical bell hardware.

```ascii
      +-----------------+
      |  Administrator  |
      +-----------------+
              |
              | HTTP / Web Interface
              v
+------------------------------------------------+
|             ESP32 Controller                   |
+------------------------------------------------+
| - Web Server (for administration)              |
| - Scheduler (manages the bell schedule)        |
| - NTP Client (for time synchronization)        |
| - Alert API Client (for alert handling)        |
+------------------------------------------------+
      |               |                        |
      | NTP           | HTTP                   | HTTPS
      v               v                        v
+--------------+  +-----------------------+  +------------------+
| NTP Server   |  |   Execution Device    |  |  External Alert  |
+--------------+  |    (Network Relay)    |  |       API        |
                  +-----------------------+  +------------------+
                            |
                            | Electrical Signal
                            v
                          +---------------------+
                          |      School Bell    |
                          +---------------------+
```

## Hardware Requirements

1. **ESP32 Controller:** An ESP32-WROOM-32 development board is recommended.
2. **Power Supply:** A stable 5V/1A power supply with a USB-C connector.
3. **Execution Device:** A network-controlled relay that can be triggered via an HTTP GET request. The controller and the relay must be on the same local network.

## Installation & Setup

### 1. Flash the Firmware

1. Clone this repository: `git clone https://github.com/your-username/esp32-smart-bell.git`
2. Open the project in your preferred Arduino IDE or PlatformIO environment.
3. Compile and upload the firmware to your ESP32 board.

### 2. Initial Wi-Fi Configuration

1. On its first boot, the ESP32 will start in Access Point (AP) mode.
2. Using your phone or computer, connect to the Wi-Fi network named `BellScheduler-XXXX`.
3. A captive portal should automatically open in your browser (if not, navigate to `192.168.4.1`).
4. On this portal, select your local Wi-Fi network (SSID), enter its password, and provide the initial credentials for the admin web interface.
5. Save the configuration. The device will restart and connect to your local network.

### 3. Access the Web Interface

1. Find the IP address of the ESP32 on your local network (you can check your router's DHCP client list).
2. Open a web browser and navigate to `http://<your-esp32-ip>`.
3. Log in using the admin credentials you created during the setup.

## Configuration

All system parameters can be configured via the web interface:

- **Schedule Management:** Create, edit, delete, and enable/disable bell events. Set the time, days of the week, ring duration, and event type for each entry.
- **System Settings:**
  - Configure the IP address or URL of the network relay.
  - Set up the external alert API endpoint and any required authentication tokens.
  - Adjust default timing parameters (`T_ring`, `T_pre_alert`, `T_check`).
- **Security:** Change the admin password.

## API for the Execution Device

The controller expects the network relay to expose a simple HTTP GET API. You can easily build one with another ESP device or use an off-the-shelf solution.

| Action | Example Request |
| :--- | :--- |
| **Ring a standard bell** | `http://<relay-ip>/ring?duration=3000` |
| **Ring a pre-alert bell** | `http://<relay-ip>/ring?type=pre&duration=500` |
| **Turn on the alarm signal** | `http://<relay-ip>/alarm?state=on` |
| **Turn off the alarm/bell** | `http://<relay-ip>/alarm?state=off` |

## Security Considerations

- The web interface should be protected by a strong password.
- The device should be placed on a trusted network. For critical infrastructure, consider using a separate VLAN.
- Communication with external alert APIs should use HTTPS to protect data integrity.

## Contributing

Contributions are welcome and appreciated! Here's how you can contribute:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please make sure to update tests as appropriate and adhere to the existing coding style.

## License

This library is licensed under the CSSM Unlimited License v2.0 (CSSM-ULv2). See the [LICENSE](LICENSE) file for details.
