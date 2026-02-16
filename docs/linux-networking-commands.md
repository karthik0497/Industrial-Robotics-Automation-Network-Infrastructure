# Linux Networking Commands & Debugging Cheat Sheet

This guide provides essential Linux terminal commands for network diagnostics, troubleshooting, and system information gathering. It is designed for engineers and technicians working on the Industrial Robotics Automation Network.

## 1. Network Interface & IP Configuration
Check your current network settings, IP addresses, and MAC addresses.

| Command | Description | Example Output / Usage |
| :--- | :--- | :--- |
| **`ip addr show`** | **(Recommended)** Lists all network interfaces and their IP addresses/masks. | `inet 192.168.10.5/24` |
| `ifconfig` | (Legacy) Similar to `ip addr` but deprecated. | `inet 192.168.10.5 netmask 255.255.255.0` |
| `ip link show` | Shows the status (UP/DOWN) of network interfaces. | `state UP` means the cable is connected. |
| `nmcli devise status` | fast way to check verify network status | `enp3s0 connected 192.168.1.13` |

## 2. Connectivity Testing
Verify if devices can talk to each other and check for packet loss.

| Command | Description | Example Usage |
| :--- | :--- | :--- |
| **`ping <IP>`** | Checks reachability. Use `-c 4` to stop after 4 pings. | `ping -c 4 192.168.20.101` |
| `ping <hostname>` | Checks reachability using DNS name. | `ping robot-controller-01` |
| **`traceroute <IP>`** | Trace the path a packet takes to the destination. Shows routers/hops. | `traceroute 8.8.8.8` |
| `tracepath <IP>` | Similar to traceroute, doesn't require root. | `tracepath 192.168.40.1` |
| `mtr <IP>` | **(Real-time)** Combines ping and traceroute. Great for finding intermittent loss. | `mtr 192.168.10.1` |

## 3. Routing & Gateway
Check how traffic is leaving your system.

| Command | Description | Example Usage |
| :--- | :--- | :--- |
| **`ip route show`** | Shows the routing table. Look for `default via`. | `default via 192.168.40.1 dev eth0` |
| `route -n` | Legacy command for routing table. | `0.0.0.0 192.168.40.1 0.0.0.0 UG` |

## 4. Ports & Services
Check which ports are open and listening (e.g., Modbus TCP port 502, SSH port 22).

| Command | Description | Example Usage |
| :--- | :--- | :--- |
| **`ss -tulpn`** | **(Fast)** Shows all listening TCP/UDP ports and processes. | `ss -tulpn \| grep 502` |
| `netstat -tulpn` | (Legacy) Shows listening ports. | `netstat -tulpn` |
| `telnet <IP> <Port>` | Tests if a specific port is open on a remote device. | `telnet 192.168.20.101 502` |
| `nc -zv <IP> <Port>` | **Netcat**: Check if a port is open without sending data. | `nc -zv 192.168.20.101 502` |

## 5. DNS & Hostname
Troubleshoot name resolution issues.

| Command | Description | Example Usage |
| :--- | :--- | :--- |
| `hostname` | Shows the system's hostname. | `hostname` |
| `hostname -I` | Shows all IP addresses of the host. | `192.168.10.5 172.17.0.1` |
| `nslookup <domain>` | Queries DNS server for an IP. | `nslookup google.com` |
| `dig <domain>` | Detailed DNS query tool. | `dig google.com` |
| `cat /etc/resolv.conf` | View configured DNS servers. | `nameserver 8.8.8.8` |

## 6. Advanced Diagnostics
Deep dive into network traffic.

| Command | Description | Example Usage |
| :--- | :--- | :--- |
| **`tcpdump -i <interface>`** | Captures packets. **Use with caution** (verbose). | `tcpdump -i eth0 port 502` |
| `ip neigh show` | Shows the ARP table (IP to MAC address mapping). | `192.168.10.1 dev eth0 lladdr 00:11:22:33:44:55` |
| `arp -a` | Legacy ARP table command. | `(192.168.10.1) at 00:11:22:33:44:55` |

## 7. System Information
General system health checks.

| Command | Description | Example Usage |
| :--- | :--- | :--- |
| `uptime` | System run time and load average. | `up 20 days, 1:30` |
| `lsblk` | List block devices (disks). | `sda 500G` |
| `df -h` | Disk space usage (human readable). | `/dev/sda1 20G used` |
| `free -h` | Memory (RAM) usage. | `Mem: 16Gi totally, 8Gi used` |
| `top` / `htop` | Real-time process monitoring. | (Interactive Interface) |
