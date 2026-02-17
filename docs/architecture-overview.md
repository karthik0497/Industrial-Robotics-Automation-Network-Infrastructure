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

## 2.1 Detailed Network Architecture Map (Full Inventory)

This diagram details every device in the facility, including Security Zones and IP Addresses.

```mermaid
graph TD
    %% --- Security Zones Definition ---
    subgraph ZoneRed ["Zone Red: External (Untrusted)"]
        direction TB
        Internet((Internet / WAN))
    end

    subgraph ZoneYellow ["Zone Yellow: DMZ (VLAN 50)"]
        direction TB
        MainRouter[Main Industrial Router<br/>Gateway: *External IP*]
        MgmtServer[Mgmt Server<br/>192.168.50.10]
    end

    subgraph ZoneGreen ["Zone Green: Restricted (VLAN 40)"]
        direction TB
        EngRouter[Eng Router<br/>GW: 192.168.40.1]
        
        subgraph Eng_Devices ["Engineering Laptops"]
            EngLap1[ENG-LAP-01<br/>.101]
            EngLap2[ENG-LAP-02<br/>.102]
            EngDHCP[DHCP Pool<br/>.50-.100]
        end
    end

    subgraph ZoneBlue ["Zone Blue: Critical Industrial (VLAN 10, 20, 30)"]
        direction TB
        
        %% VLAN 10
        subgraph VLAN10 ["VLAN 10: Robotics"]
            direction TB
            RobotRouter[Robot Router<br/>GW: 192.168.10.1]
            Switch10[Switch-10<br/>.200]
            
            subgraph Fanuc_Robots ["Fanuc R-2000iC"]
                R01[Robot-01<br/>.101]
                R02[Robot-02<br/>.102]
                R03[Robot-03<br/>.103]
                R04[Robot-04<br/>.104]
                R05[Robot-05<br/>.105]
            end
            
            subgraph Kuka_Robots ["Kuka KR 60"]
                R06[Robot-06<br/>.106]
                R07[Robot-07<br/>.107]
                R08[Robot-08<br/>.108]
                R09[Robot-09<br/>.109]
                R10[Robot-10<br/>.110]
            end
        end

        %% VLAN 20
        subgraph VLAN20 ["VLAN 20: PLCs"]
            direction TB
            PLCRouter[PLC Router<br/>GW: 192.168.20.1]
            
            subgraph Siemens_PLCs ["Siemens S7-1500"]
                P01[PLC-01<br/>.101]
                P02[PLC-02<br/>.102]
                P03[PLC-03<br/>.103]
            end
            
            subgraph AB_PLCs ["Allen-Bradley ControlLogix"]
                P04[PLC-04<br/>.104]
                P05[PLC-05<br/>.105]
                P06[PLC-06<br/>.106]
                P07[PLC-07<br/>.107]
                P08[PLC-08<br/>.108]
                P09[PLC-09<br/>.109]
            end

            subgraph Omron_PLCs ["Omron NJ"]
                P10[PLC-10<br/>.110]
                P11[PLC-11<br/>.111]
                P12[PLC-12<br/>.112]
            end
        end

        %% VLAN 30
        subgraph VLAN30 ["VLAN 30: Vision / Cameras"]
            direction TB
            CamRouter[Camera Router<br/>GW: 192.168.30.1]
            NVR01[NVR-01<br/>.250]

            subgraph Cognex_Cams ["Cognex"]
                C01[Cam-01<br/>.101]
                C02[Cam-02<br/>.102]
                C03[Cam-03<br/>.103]
            end
            
            subgraph Keyence_Cams ["Keyence"]
                C04[Cam-04<br/>.104]
                C05[Cam-05<br/>.105]
                C06[Cam-06<br/>.106]
            end

            subgraph Basler_Cams ["Basler"]
                C07[Cam-07<br/>.107]
                C08[Cam-08<br/>.108]
                C09[Cam-09<br/>.109]
            end
        end
    end

    %% --- Connectivity ---
    Internet -->|Firewall Rule| MainRouter
    MainRouter --- MgmtServer
    
    %% Zone Routing
    MainRouter -->|Route: 192.168.40.x| EngRouter
    MainRouter -->|Route: 192.168.10.x| RobotRouter
    MainRouter -->|Route: 192.168.20.x| PLCRouter
    MainRouter -->|Route: 192.168.30.x| CamRouter

    %% Engineering Access
    EngRouter --> EngLap1
    EngRouter --> EngLap2
    EngRouter -.-> EngDHCP

    %% Robotic Cell Connectivity
    RobotRouter --> Switch10
    Switch10 --> R01 & R02 & R03 & R04 & R05
    Switch10 --> R06 & R07 & R08 & R09 & R10

    %% PLC Connectivity
    PLCRouter --> P01 & P02 & P03
    PLCRouter --> P04 & P05 & P06 & P07 & P08 & P09
    PLCRouter --> P10 & P11 & P12

    %% Camera Connectivity
    CamRouter --> C01 & C02 & C03
    CamRouter --> C04 & C05 & C06
    CamRouter --> C07 & C08 & C09
    CamRouter --> NVR01

    %% --- Styling ---
    classDef red fill:#ffdddd,stroke:#ff0000,stroke-width:2px;
    classDef yellow fill:#ffffdd,stroke:#ffd700,stroke-width:2px;
    classDef green fill:#ddffdd,stroke:#00aa00,stroke-width:2px;
    classDef blue fill:#e6f3ff,stroke:#0066cc,stroke-width:2px;
    classDef router fill:#333,color:#fff,stroke:#000,stroke-width:2px;
    classDef switch fill:#555,color:#fff,stroke:#000,stroke-width:2px;

    class Internet red;
    class MainRouter,MgmtServer yellow;
    class EngRouter,EngLap1,EngLap2,EngDHCP green;
    class RobotRouter,PLCRouter,CamRouter router;
    class Switch10,NVR01 switch;
    
    class R01,R02,R03,R04,R05,R06,R07,R08,R09,R10 blue;
    class P01,P02,P03,P04,P05,P06,P07,P08,P09,P10,P11,P12 blue;
    class C01,C02,C03,C04,C05,C06,C07,C08,C09 blue;
```

![Detailed Network Architecture Visual (Generated)](./assets/detailed_network_architecture.png)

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

## 6. Detailed Component Flow

This section details the physical and logical flow of connections from the core network down to individual systems.

### Logical Flow Diagram
```mermaid
graph LR
    MR[Main Router] -->|Core Network| NAT[NAT / Firewall Block]
    NAT -->|Filtered Traffic| IR[Isolation Router]
    IR -->|Uplink| SW[Network Switch]
    
    subgraph "Device Block"
        SW --> SYS1[System 1 (Robot)]
        SW --> SYS2[System 2 (PLC)]
        SW --> SYS3[System 3 (HMI)]
    end
    
    style NAT fill:#f9f,stroke:#333,stroke-width:2px
    style IR fill:#bbf,stroke:#333,stroke-width:2px
    style SW fill:#dfd,stroke:#333,stroke-width:2px
```

### Visual Architecture
![Detailed Network Diagram](./assets/network_diagram.png)

