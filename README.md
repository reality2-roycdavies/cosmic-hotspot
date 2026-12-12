# WiFi Hotspot Applet for COSMIC Desktop

A WiFi hotspot toggle applet for the [COSMIC desktop environment](https://system76.com/cosmic) on Linux. Quickly create and manage a WiFi hotspot from your panel.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Rust](https://img.shields.io/badge/rust-1.93%2B-orange.svg)
![COSMIC](https://img.shields.io/badge/desktop-COSMIC-purple.svg)

## Features

- **Native COSMIC Panel Applet**: Integrates directly into the COSMIC panel
- **Hotspot Toggle**: Enable/disable WiFi hotspot with one click
- **Status Icons**: Icon reflects hotspot state (active/inactive)
- **NAT Support**: Optional polkit policy for passwordless NAT configuration
- **Settings Page**: Configurable via [COSMIC Extras](https://github.com/reality2-roycdavies/cosmic-applet-settings)

## Requirements

The applet uses NetworkManager and its `nmcli` command. Choose a Wi-Fi adapter that supports access point mode. For a Wi-Fi uplink, use a second Wi-Fi adapter for the hotspot. You can also share an Ethernet connection.

Before switching on the hotspot, open **Settings**, select the hotspot and internet interfaces, and replace the default network password. The applet stores it in its local configuration file.

## Screenshots

![WiFi Hotspot settings in COSMIC Extras](screenshots/settings-inline.png)
*WiFi Hotspot settings in COSMIC Extras*

## Installation

### Prerequisites

- [Rust](https://rustup.rs/) toolchain (1.93+)
- [just](https://github.com/casey/just) command runner
- System libraries:

```bash
# Debian/Ubuntu/Pop!_OS
sudo apt install libwayland-dev libxkbcommon-dev libssl-dev pkg-config just

# Fedora
sudo dnf install wayland-devel libxkbcommon-devel openssl-devel just

# Arch
sudo pacman -S wayland libxkbcommon openssl just
```

### Build and Install

```bash
git clone https://github.com/reality2-roycdavies/cosmic-hotspot.git
cd cosmic-hotspot

# Build release binary
just build-release

# Install binary, desktop entry, and icons to ~/.local
just install-local
```

Then add the applet to your COSMIC panel via **Settings -> Desktop -> Panel -> Applets**.

### Optional: NAT Helper (for passwordless hotspot)

To allow the applet to configure NAT without prompting for a password each time:

```bash
just install-policy
```

This installs a NAT helper script and polkit policy (requires sudo). To remove:

```bash
just uninstall-policy
```

### Other just commands

```bash
just build-debug       # Debug build
just run               # Build debug and run
just run-release       # Build release and run
just check             # Run clippy checks
just fmt               # Format code
just clean             # Clean build artifacts
just uninstall-local   # Remove installed files
```

### Uninstalling

```bash
just uninstall-local
just uninstall-policy   # If NAT policy was installed
```

## Related COSMIC Applets

These applets can share one settings window through [COSMIC Extras](https://github.com/reality2-roycdavies/cosmic-applet-settings).

| Applet | Description |
|--------|-------------|
| **[COSMIC Extras](https://github.com/reality2-roycdavies/cosmic-applet-settings)** | Settings for community applets |
| **[cosmic-runkat](https://github.com/reality2-roycdavies/cosmic-runkat)** | Animated running cat CPU indicator for the panel |
| **[cosmic-bing-wallpaper](https://github.com/reality2-roycdavies/cosmic-bing-wallpaper)** | Daily Bing wallpaper manager with auto-update |
| **[cosmic-pie-menu](https://github.com/reality2-roycdavies/cosmic-pie-menu)** | Radial/pie menu app launcher with gesture support |
| **[cosmic-tailscale](https://github.com/reality2-roycdavies/cosmic-tailscale)** | Tailscale VPN status and control applet |

### Other Related Projects

| Project | Description |
|---------|-------------|
| **[cosmic-konnect](https://github.com/reality2-roycdavies/cosmic-konnect)** | Device connectivity and sync between Linux and Android |
| **[cosmic-konnect-android](https://github.com/reality2-roycdavies/cosmic-konnect-android)** | Android companion app for Cosmic Konnect |

## License

MIT License - See [LICENSE](LICENSE) for details.

## Acknowledgments

- [System76](https://system76.com/) for the COSMIC desktop environment
