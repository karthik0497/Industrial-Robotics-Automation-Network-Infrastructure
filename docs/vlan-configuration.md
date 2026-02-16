# VLAN Configuration Guide

This document defines the Virtual Local Area Network (VLAN) tagging and port configuration strategy to ensure traffic isolation.

## 1. VLAN ID Table

| VLAN ID | Name | Description | Priority (CoS) |
|:-------:|:-----|:------------|:--------------:|
| **10** | ROBOTS | Robotic Arm Control Traffic | 5 (High) |
| **20** | PLCS | Logic Controller Traffic | 6 (Realtime)|
| **30** | CAMERAS | Vision System Video Streams | 4 (Video) |
| **40** | ENGINEERING | Laptop / Dev Access | 0 (Best Effort) |
| **50** | MANAGEMENT | SCADA / Servers | 2 (Medium) |
| **1** | DEFAULT | **UNUSED / BLACKHOLE** | N/A |

> **Security Note**: VLAN 1 is the default native VLAN on many switches. It is effectively disabled by moving all used ports to specific VLANs and setting the "Native VLAN" on trunks to an unused ID (e.g., 999) to prevent VLAN Hopping attacks.

## 2. Switch Port Configuration Strategy

### Access Ports (End Devices)
Ports connected to end devices (Robots, PLCs) must be configured as **Access Ports**.
*   **Mode**: Access
*   **VLAN**: Specific to device type (e.g., VLAN 10 for Robot).
*   **Security**: Port Security enabled (Sticky MAC).

**Example Command (Cisco IOS):**
```cisco
interface GigabitEthernet0/1
 description ROBOT-01
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security mac-address sticky
 spanning-tree portfast
 no shutdown
```

### Trunk Ports (Inter-Switch / Router Uplinks)
Ports connecting the Core Switch to the Main Router or other Switches must be **Trunk Ports**.
*   **Mode**: Trunk (802.1Q)
*   **Allowed VLANs**: 10, 20, 30, 40, 50 ONLY.
*   **Native VLAN**: 999 (Unused)

**Example Command:**
```cisco
interface GigabitEthernet0/24
 description UPLINK-TO-ROUTER
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50
 no shutdown
```

## 3. Tagging Standards (802.1Q)
All traffic passing between the Isolated Routers and the Core Router is **TAGGED**.
*   The Main Router uses "Router-on-a-Stick" configuration (Sub-interfaces) to read these tags.
*   Ensure MTU is set to 1500 or higher to accommodate tags if QinQ is used (not applicable here).
