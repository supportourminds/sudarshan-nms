# Sudarshan NMS - Network Management System

**Sudarshan NMS** is a complete network management system that runs in Docker on a single Linux server. It gives
operations teams one console to monitor, alert on, document and secure their network.

Supplied by **Ourminds Meta Service Pvt Ltd** - support: [supportourminds@gmail.com](mailto:supportourminds@gmail.com)

## What is included

| Module | What it does |
|---|---|
| **NMS** | Monitoring of routers, switches, firewalls and servers over SNMP: status, interfaces, bandwidth, errors, sensors, health; alerting by e-mail; dashboards and NOC wallboard |
| **Map** | Live network topology and weather maps with link utilisation |
| **Config Backup** | Scheduled backup of device configurations with history and change comparison |
| **IPAM** | IP address and prefix management, synchronised with the discovered devices |
| **Logs** | Central syslog collection and search, with dashboards per device type |
| **Firewall** | Built-in access control for the web interface |
| **User Access** | Per-user rights for NMS, Config Backup, IPAM, Map and Logs; graph-only users for customers |

## Download

Download the latest version from the **[Releases](../../releases/latest)** page:

| File | What it is |
|---|---|
| `Sudarshannms-full.tar` (about 1.3 GB) | the complete delivery: installer, all Docker images, offline packages for Ubuntu 22.04, documentation |
| `Sudarshannms-full.tar.sha256` | checksum to verify the download |

No internet access is needed on the server during installation: everything is inside the download.

## Install

Requirements: 64-bit Linux server (Ubuntu 22.04 / 24.04 or Debian 12), 4 CPU cores, 8 GB RAM, 60 GB free disk,
Docker Engine 24+ with the Compose plugin (offline packages for Ubuntu 22.04 are included), free ports
**8000/tcp** (web), **514/tcp+udp** (syslog) and **162/udp** (SNMP traps).

```
# on the server, as root, in the folder with the two downloaded files
sha256sum -c Sudarshannms-full.tar.sha256          # must print: Sudarshannms-full.tar: OK
tar xf Sudarshannms-full.tar -C /root
cd /root/Sudarshannms-full
sudo ./install.sh
```

The installer takes about 5-15 minutes. Then open `http://<server-ip>:8000` and sign in with
**`admin` / `India@123`** - change this password right after the first login (user menu > **My Settings**).

Full instructions (requirements, offline install, after installation, backup, troubleshooting, HTTPS, uninstall):

- [Installation Guide (English)](docs/INSTALLATION-GUIDE.pdf)
- [इंस्टॉलेशन गाइड (हिंदी)](docs/INSTALLATION-GUIDE-HINDI.pdf)
- [Product Overview](docs/README.pdf)

The same documents are inside the download.

## License

A new installation runs as a **7-day trial**. To keep using Sudarshan NMS after the trial, an activation code is
needed (1 week, 1 month, 1 year or lifetime). Activation codes are issued by **Ourminds Meta Service Pvt Ltd** for
each installation - contact [supportourminds@gmail.com](mailto:supportourminds@gmail.com).
Enter the code on the **License** page (`http://<server-ip>:8000/license`).

The Docker images are signed and locked: do not modify or rebuild them. Updates are published as new releases.

## Support

**Ourminds Meta Service Pvt Ltd** - [supportourminds@gmail.com](mailto:supportourminds@gmail.com)

Please include the version (shown under **About**) and a description or screenshot of the problem.

## Open-source components

Sudarshan NMS includes open-source components that are distributed under their own licenses:
LibreNMS (GPL-3.0, [source](https://github.com/librenms/librenms)),
OpenObserve (AGPL-3.0, [source](https://github.com/openobserve/openobserve)),
NetBox (Apache-2.0, [source](https://github.com/netbox-community/netbox)),
Oxidized (Apache-2.0, [source](https://github.com/ytti/oxidized)) and
PHP Network Weathermap (MIT, [source](https://github.com/howardjones/network-weathermap)),
plus the MariaDB, PostgreSQL, Redis and Valkey database images. The list is also on the **About** page under
**Third-party licenses**.
