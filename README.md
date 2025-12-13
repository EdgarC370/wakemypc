# WakeMyPC

An Android app that wakes a home PC remotely via Wake-on-LAN (WOL) and then connects to it over SSH — all from your phone, from anywhere on the internet.

## Features

- **Wake-on-LAN** — send a magic packet to wake your PC on the local network via UDP broadcast
- **Remote WOL via SSH** — if you're away from home, SSH into your router first and send the magic packet from there, so your PC wakes even when you're off the local network
- **SSH connection management** — configure SSH host, port, username, and password; the connection is established asynchronously so the UI stays responsive
- **MikroTik support** — optional router LAN IP field for MikroTik-based home networks
- **Persistent settings** — all configuration is stored locally on the device

## Tech Stack

| Component | Technology |
|---|---|
| Platform | Android (Kotlin) |
| Async | Kotlin Coroutines |
| SSH client | JSch (0.1.55) |
| Minimum SDK | Android (see `build.gradle`) |

## Getting Started

**Prerequisites:** Android Studio, JDK 17+

1. Clone the repo and open in Android Studio
2. Let Gradle sync dependencies
3. Run on a device or emulator with internet permission granted

## Configuration

When the app launches, fill in:

| Field | Description |
|---|---|
| PC MAC Address | The MAC address of the machine to wake (e.g. `04:7C:16:00:4D:13`) |
| Broadcast IP | LAN broadcast address (e.g. `192.168.1.255`) |
| Router LAN IP | Optional — for sending WOL via MikroTik or similar router |
| SSH Host | WAN IP, DDNS hostname, or LAN IP of your SSH server |
| SSH Port | SSH port (default `22`, or a custom port for security) |

## Use Case

Running a self-hosted server or NAS on a home PC? This app lets you keep the machine off when not in use (saving power) while still being able to bring it online remotely within seconds — no always-on cloud dependency required.

## License

MIT
