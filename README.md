# Industrial Robotics & Automation Network Infrastructure

**A Professional, Secure, and Scalable Network Deployment Guide**

## 📌 Project Overview
This repository contains the complete documentation, configuration files, and architectural diagrams for a modern industrial automation facility. The system supports **10 Industrial Robots, 12 PLCs, 9 Cameras, and Engineering workstations**, utilizing a **Centralized + Isolated** network architecture to ensure security and performance.

### 🚀 Key Features
*   **Physical Isolation**: Critical cells (Robots, PLCs) sit behind dedicated routers.
*   **VLAN Segmentation**: Traffic is strictly separated by type (VLAN 10, 20, 30, 40).
*   **Security-First Design**: Firewall rules, whitelisting, and "Defense in Depth".
*   **Scalable**: IP addressing plan allows for easy addition of new devices.

---

## 📂 Repository Structure

```text
industrial-automation-network/
│
├── README.md                   <-- You are here
├── device-list.csv             <-- Complete Inventory (IPs, MACs, Locations)
│
├── docs/                       <-- Detailed Documentation
│   ├── networking-basics.md      <-- 🆕 START HERE: Visual Guide to Networking Concepts
│   ├── architecture-overview.md
│   ├── ip-addressing-plan.md
│   ├── router-configurations.md
│   ├── security-plan.md
│   ├── vlan-configuration.md
│   ├── troubleshooting-guide.md
│   └── linux-networking-commands.md
│
├── diagrams/                   <-- Network Visualization
│   ├── physical-layout.png
│   ├── logical-network.png
│   └── router-architecture.png
│
└── configs/                    <-- Configuration Templates
    ├── main-router-config.txt
    ├── robot-router-config.txt
    ├── plc-router-config.txt
    ├── camera-router-config.txt
    └── engineering-router-config.txt
```

---

## 📖 Definitions & Concepts

### What is a PLC?
**Programmable Logic Controller**. An industrial computer ruggedized and adapted for the control of manufacturing processes, such as assembly lines or robotic devices. It is the "brain" of the cell.

### 🎓 Learning Resources
**New to Networking?** Check out our visual guide:
👉 **[Industrial Networking 101: Visual Guide](docs/networking-basics.md)**
*   Learn about **VLANs** with the "Highway Analogy".
*   Understand **NAT** with the "Secure Building" concept.
*   See how **IPs** work with flow diagrams.
*   Master the terminal with our **[Linux Networking Cheat Sheet](docs/linux-networking-commands.md)**.

### What is an Industrial Robot?
A programmable mechanical arm used for tasks like welding, painting, or assembly. In networking terms, it is a critical endpoint that requires low-latency communication.

### What is a VLAN?
**Virtual Local Area Network**. A method of creating separate networks within a single physical switch. 
*   *Why use it?* It stops "chatter" (broadcast traffic) from 9 Cameras flooding the network and slowing down the PLCs.

### What is NAT?
**Network Address Translation**. It allows us to hide the internal IP addresses of our robots (e.g., `192.168.10.101`) behind a single Router IP. This adds a layer of security—an attacker on the outside cannot directly "see" or target a specific robot.

### Why Network Segmentation?
Just like a submarine has watertight doors, our network has "Segments". If a virus infects an Engineering Laptop (VLAN 40), it cannot spread to the Robots (VLAN 10) because the "door" (Firewall) is closed by default.

---

## 🛠️ How to Configure a New Device

1.  **Identify the Device Type**: Is it a Robot, PLC, Camera, or Laptop?
2.  **Consult the IP Plan**: Open `docs/ip-addressing-plan.md` and find the next available IP in the correct VLAN.
3.  **Set Static IP**:
    *   **IP**: Assigned from plan (e.g., `192.168.10.105`)
    *   **Subnet**: `255.255.255.0`
    *   **Gateway**: The Router IP for that VLAN (e.g., `192.168.10.1`)
4.  **Connect to Faceplate**: Plug the Ethernet cable into the correct Switch Port (ensure the port is configured for the correct VLAN).
5.  **Verify**: Use the steps in `docs/troubleshooting-guide.md` to ping the gateway.

---

## ⚠️ Troubleshooting Quick Tips
*   **Cannot Connect?** Check if you are on the correct VLAN. An Engineering Laptop (VLAN 40) cannot direct-connect to a Camera (VLAN 30) without going through the router.
*   **Packet Loss?** Check for IP Conflicts. Did two people use `.101`?
*   **Robot Error?** Ensure the Firewall isn't blocking Port 502 (Modbus).

---
*Created by Antigravity Industrial Systems Design*
