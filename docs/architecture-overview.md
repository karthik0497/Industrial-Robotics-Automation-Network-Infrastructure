# System Architecture Overview

This document provides a high-level overview of the industrial automation network architecture, designed for security, scalability, and robust performance.

## 1. Top-Level Design Philosophy

The network follows a **Centralized + Isolated** hybrid architecture.
- **Central Core**: A main industrial router handles Inter-VLAN routing, Firewalling, and Internet/WAN access.
- **Isolation Zones**: Critical subsystems (Robots, PLCs, Cameras) are placed behind their own dedicated "Cell Routers". This uses **NAT (Network Address Translation)** to completely hide internal device IPs from the wider network, preventing IP conflicts and unauthorized scanning.

## 2. Network Diagram (Mermaid)

```mermaid
graph TD
    Internet((Internet / WAN)) -->|Firewall| MainRouter[Main Industrial Router]
    
    subgraph "VLAN 50: Management"
        MgmtServer[Management Server]
        MainRouter --- MgmtServer
    end

    subgraph "VLAN 10: Robotics Cell"
        MainRouter -->|192.168.10.1| RobotRouter[Robot Isolated Router]
        RobotRouter -->|Subnet 192.168.10.x| R1[Robot-01]
        RobotRouter --> R2[Robot-02]
        RobotRouter --> R3[...Robot-10]
    end

    subgraph "VLAN 20: PLC Control"
        MainRouter -->|192.168.20.1| PLCRouter[PLC Isolated Router]
        PLCRouter -->|Subnet 192.168.20.x| P1[PLC-01]
        PLCRouter --> P2[PLC-02]
        PLCRouter --> P3[...PLC-12]
    end

    subgraph "VLAN 30: Vision Systems"
        MainRouter -->|192.168.30.1| CamRouter[Camera Isolated Router]
        CamRouter -->|Subnet 192.168.30.x| C1[Cam-01]
        CamRouter --> C2[Cam-02]
        CamRouter --> C3[...Cam-09]
    end

    subgraph "VLAN 40: Engineering Access"
        MainRouter -->|192.168.40.1| EngRouter[Engineering Isolated Router]
        EngRouter -->|Subnet 192.168.40.x| L1[ENG-LAP-01]
        EngRouter --> L2[ENG-LAP-02]
    end
```

## 3. Device Grouping & VLAN Strategy

| Group | VLAN ID | Subnet | Gateway | Function |
|-------|---------|--------|---------|----------|
| **Robotics** | 10 | 192.168.10.0/24 | 192.168.10.1 | High-speed motion control traffic. Isolated to prevent broadcast storms. |
| **PLC Control** | 20 | 192.168.20.0/24 | 192.168.20.1 | Critical logic/IO traffic. Prioritized QoS. |
| **Cameras** | 30 | 192.168.30.0/24 | 192.168.30.1 | High-bandwidth video streams. Segregated to save bandwidth for control. |
| **Engineering** | 40 | 192.168.40.0/24 | 192.168.40.1 | Diagnostic and programming access. Restricted access to other VLANs. |
| **Management** | 50 | 192.168.50.0/24 | 192.168.50.1 | SCADA, Historians, and Remote Access Servers. |

## 4. Security Zones

*   **Zone Red (External)**: WAN / Internet. Completely untrusted.
*   **Zone Yellow (DMZ)**: Management VLAN 50. Limited exposure.
*   **Zone Green (Restricted)**: Engineering VLAN 40. Trusted users only.
*   **Zone Blue (Critical)**: PLCs, Robots, Cameras. **No direct internet access**. Access only via Engineering or Management jump hosts.

## 5. Routing Logic

1.  **Inter-VLAN Communication**: Handled by the **Main Router**.
    *   Traffic from Robots to PLCs must pass through the Core.
    *   Traffic is filtered by ACLs (e.g., Robots can *only* talk to their assigned PLCs, not to Cameras).
2.  **Double NAT**:
    *   Devices inside the robot cell (e.g., `192.168.10.101`) are NAT'ed by the `Robot Router`.
    *   From outside, they might appear as a single specific IP or Port Forward depending on the configuration.
    *   *Note: For this simplified setup, we are using standard routing with ACLs, but the "Isolated Router" hardware capability supports 1:1 NAT if IP overlap occurs in future expansions.*
