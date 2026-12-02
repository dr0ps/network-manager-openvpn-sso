# NetworkManager OpenVPN SSO Plugin

A NetworkManager VPN plugin that adds OAuth 2.0 / OIDC Single Sign-On (SSO) support for OpenVPN connections.

[![CI](https://github.com/dr0ps/network-manager-openvpn-sso/actions/workflows/ci.yml/badge.svg)](https://github.com/dr0ps/network-manager-openvpn-sso/actions/workflows/ci.yml)
[![Release](https://github.com/dr0ps/network-manager-openvpn-sso/actions/workflows/release.yml/badge.svg)](https://github.com/dr0ps/network-manager-openvpn-sso/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Features

- **Browser-based SSO authentication** - Opens your default browser for OAuth/OIDC login
- **Automatic OAuth discovery** - Discovers authentication URLs from the OpenVPN server
- **Desktop notifications** - Shows connection status via system notifications
- **Full NetworkManager integration** - Works seamlessly with NetworkManager and network applets

## Installation

### Arch Linux

```bash
# From AUR or download from releases
sudo pacman -U networkmanager-openvpn-sso-*.pkg.tar.zst
```

### Debian / Ubuntu

```bash
sudo dpkg -i networkmanager-openvpn-sso_*_amd64.deb
sudo apt-get install -f  # Install any missing dependencies
```

### Fedora / RHEL / CentOS

```bash
sudo dnf install networkmanager-openvpn-sso-*.x86_64.rpm
```

### Other Linux Distributions

```bash
# Download and extract the tarball
tar -xzf nm-openvpn-sso-service-linux-x86_64.tar.gz

# Run the install script
sudo ./install.sh
```

## Usage

### Importing an OpenVPN Configuration

1. Import your `.ovpn` file using NetworkManager:

```bash
nmcli connection import type openvpn file your-vpn-config.ovpn
```

2. Modify the connection to use the SSO plugin:

```bash
# Get the connection name
nmcli connection show | grep vpn

# Update to use SSO plugin
nmcli connection modify "your-vpn-name" vpn.service-type org.freedesktop.NetworkManager.openvpn-sso
```

3. Connect to the VPN:

```bash
nmcli connection up "your-vpn-name"
```

Your default browser will open for SSO authentication. After successful login, the VPN connection will be established automatically.

### Using an OpenVPN configuration file directly

Instead of importing, a connection can point at an `.ovpn` file with the `config` item, for example for options that NetworkManager's import doesn't carry over (such as `tls-crypt-v2`). OpenVPN runs as root, so the plugin only runs configuration files from `/etc/openvpn/client` that are owned by root and not writable by group or others:

```bash
sudo install -o root -g root -m 600 your-vpn-config.ovpn /etc/openvpn/client/
nmcli connection add type vpn con-name "your-vpn-name" \
      vpn-type org.freedesktop.NetworkManager.openvpn-sso \
      vpn.data "config=/etc/openvpn/client/your-vpn-config.ovpn"
```

### Setting your VPN username

About once an hour the server renegotiates the connection, and OpenVPN sends the username together with the session token it got after the browser login. Some servers (for example [openvpn-auth-oauth2](https://github.com/jkroepke/openvpn-auth-oauth2) with the username taken from the SSO identity) only accept the token together with your real account name. Without a configured username the plugin sends the placeholder `oauth`. The server then rejects the token and the session ends about an hour after connecting with `auth-failure (auth-token)`.

If that happens, set the username you log in with:

```bash
nmcli connection modify "your-vpn-name" +vpn.data username=your-username
```

In GNOME Settings, nm-connection-editor and the KDE Plasma network settings you can enter it in the **Username** field of the connection settings instead.

### Using with Network Manager GUI

#### GNOME

The VPN connection will appear in your system's network settings and can be activated from there. When connecting, your browser will open for authentication.

The connection settings in GNOME Settings and nm-connection-editor show the plugin's own editor with the username, the configuration file and optional gateway, port and protocol overrides. Saving keeps any other settings of the connection, such as ones set with nmcli. A configuration file must be in `/etc/openvpn/client` (see [Using an OpenVPN configuration file directly](#using-an-openvpn-configuration-file-directly)).

#### KDE Plasma

This project includes a native **plasma-nm UI plugin** that integrates directly with KDE Plasma's network applet. When installed, you can:

- Create, configure, and manage OpenVPN SSO connections from Plasma's network settings
- Import `.ovpn` files directly through the Plasma UI
- Connect and disconnect from the system tray network applet

The plugin is built automatically during installation if KDE dependencies are available.

**If the plugin is not installed**, you can still use:

1. **Command line**: `nmcli connection up "your-vpn-name"`
2. **nm-connection-editor**: GTK-based GUI that works on KDE
3. **vpn-sso-connect**: Helper script with KDialog integration (installed with this package)

## Requirements

- NetworkManager
- OpenVPN
- D-Bus
- A graphical session (for browser-based authentication)

## Building from Source

### Prerequisites

```bash
# Arch Linux
sudo pacman -S rust cargo dbus openssl pkgconf

# For the GNOME connection editor
sudo pacman -S libnm gtk3 gtk4

# For KDE Plasma integration (optional)
sudo pacman -S extra-cmake-modules qt6-base networkmanager-qt kio ki18n kcoreaddons plasma-nm

# Debian/Ubuntu
sudo apt-get install rustc cargo libdbus-1-dev libssl-dev pkg-config
# For the GNOME connection editor
sudo apt-get install libnm-dev libgtk-3-dev libgtk-4-dev

# Fedora
sudo dnf install rust cargo dbus-devel openssl-devel pkg-config
# For the GNOME connection editor
sudo dnf install NetworkManager-libnm-devel gtk3-devel gtk4-devel
```

### Build

```bash
git clone https://github.com/dr0ps/network-manager-openvpn-sso.git
cd network-manager-openvpn-sso
cargo build --release
```

### Install

```bash
sudo ./install.sh
```

### Uninstall

```bash
sudo ./uninstall.sh
```

## Configuration

The plugin doesn't store session tokens. Each connection starts with a browser login, and the session then lasts as long as the server allows: OpenVPN renews it on renegotiation with the token the server issued (`auth-gen-token`). When the server rejects that token, the plugin ends the connection and NetworkManager reports it as failed; connect again to log in.

## Troubleshooting

### Browser doesn't open

Ensure you have a default browser set and that `xdg-open` or your browser is accessible. The plugin will try multiple methods to open the browser:

1. `xdg-open` run in the user's session via `systemd-run --user`
2. `xdg-open` run via `runuser -u <user>` if the above fails
3. A direct browser launch via `runuser -u <user>`, trying in order: `vivaldi-stable`, `vivaldi`, `firefox`, `chromium`, `google-chrome-stable`, `brave`

### Connection times out

Check the NetworkManager logs for details:

```bash
journalctl -u NetworkManager -f
```

### VPN connects but no network access

Verify that the VPN routes are correctly applied:

```bash
ip route | grep tun
```

### KDE Plasma shows "missing support" message

This means the plasma-nm UI plugin is not installed. Rebuild with KDE dependencies available:

```bash
# Arch Linux
sudo pacman -S extra-cmake-modules qt6-base networkmanager-qt kio ki18n kcoreaddons plasma-nm
sudo ./install.sh
```

The VPN still works without the plugin—use `nmcli` or `nm-connection-editor` to connect.

## How It Works

1. NetworkManager activates the VPN connection
2. The plugin starts OpenVPN with management interface enabled
3. OpenVPN connects to the server and receives an SSO authentication URL
4. The plugin opens your browser to the authentication URL
5. After successful authentication, the server provides credentials
6. The plugin completes the VPN connection and configures networking

## License

MIT License - see [LICENSE](LICENSE) for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

- [GitHub Issues](https://github.com/dr0ps/network-manager-openvpn-sso/issues)

---

Made with ❤️ by [Joseph R. Quinn](https://github.com/quinnjr)
