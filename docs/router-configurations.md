# Router Configuration Details

This guide covers the configuration strategy for the main core router and the specific isolated routers. These configurations assume a standard industrial router OS (like Cisco IOS, Mikrotik RouterOS, or generic Linux-based industrial routers like Stratix/Moxa).

## 1. Main Industrial Router (Core)

The Core Router manages Inter-VLAN routing and firewall rules.

### Required Settings
*   **WAN IP**: (Provided by ISP/Facility IT)
*   **LAN Interfaces (VLAN Trunk)**:
    *   VLAN 10: 192.168.10.1/24
    *   VLAN 20: 192.168.20.1/24
    *   VLAN 30: 192.168.30.1/24
    *   VLAN 40: 192.168.40.1/24
    *   VLAN 50: 192.168.50.1/24

### Port Forwarding (NAT)
*   **Rule 1**: TCP Port 8443 (WAN) -> 192.168.50.10:443 (SCADA Web View) - *VPN Recommended instead.*
*   **Rule 2**: TCP Port 2222 (WAN) -> 192.168.40.1:22 (Jump Host SSH)

### Firewall Rules (ACL)
*   **Block**: All traffic from VLAN 30 (Cameras) to Internet (WAN). Cameras should not "phone home".
*   **Block**: All traffic from VLAN 10 (Robots) to VLAN 30 (Cameras). Robots don't need to see video streams.
*   **Allow**: VLAN 20 (PLC) <-> VLAN 10 (Robots) on Port 502 (Modbus TCP) and 44818 (EtherNet/IP).
*   **Allow**: VLAN 40 (Eng) -> ANY VLAN (Administrative Access).

---

## 2. Protected Sub-Routers (Isolation)

Each "cell" router (Robot, PLC, Camera) acts as a gateway for its specific devices.

### Robot Router Config
*   **WAN Port (Uplink)**: Connected to Core Switch VLAN 10 Trunk.
    *   IP: Static IP assigned by Core (e.g., 10.0.0.2 if using Layer 3 core, or transparent if Layer 2).
    *   *Correction*: In this flat VLAN design, these routers effectively *create* the gateway 192.168.10.1.
*   **LAN Configuration**:
    *   IP: 192.168.10.1
    *   Subnet: 255.255.255.0
    *   DHCP Server: Disabled (Static IPs preferred for Robots).
*   **NAT**:
    *   Source NAT (Masquerade): Enabled for outbound traffic (robots updating firmware - discouraged).
    *   Destination NAT: Not required unless specific external control is needed.

### PLC Router Config
*   **LAN IP**: 192.168.20.1
*   **Security**:
    *   Disable HTTP Management (HTTPS only).
    *   Disable Telnet (SSH only).
    *   **Port Security**: Verify MAC addresses of connected PLCs.

### Camera Router Config
*   **LAN IP**: 192.168.30.1
*   **QoS**:
    *   Prioritize traffic on Ports 554 (RTSP) and 80 (HTTP).
*   **Multicast**: Enable IGMP Snooping to prevent video flood.

### Engineering Router Config
*   **LAN IP**: 192.168.40.1
*   **DHCP Server**:
    *   Range: 192.168.40.50 - 192.168.40.100
    *   Lease Time: 2 Hours (Short lease for transient laptops).
