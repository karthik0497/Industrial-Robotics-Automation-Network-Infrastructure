# IP Addressing Plan

This document details the precise IP allocation for every device in the facility.

**Subnet Mask for all subnets:** `255.255.255.0` (/24)
**DNS Server:** `192.168.50.10` (Internal), `8.8.8.8` (Backup/External)

## VLAN 10: Robotics (192.168.10.0/24)
**Gateway:** 192.168.10.1 (Robot Router LAN Interface)

| IP Address | Device ID | Description |
|------------|-----------|-------------|
| 192.168.10.1 | Robot-Router | Default Gateway (LAN Side) |
| 192.168.10.2 - .99 | *Reserved* | Future Expansion |
| 192.168.10.101 | Robot-01 | Fanuc R-2000iC (Cell A) |
| 192.168.10.102 | Robot-02 | Fanuc R-2000iC (Cell A) |
| 192.168.10.103 | Robot-03 | Fanuc R-2000iC (Cell B) |
| 192.168.10.104 | Robot-04 | Fanuc R-2000iC (Cell B) |
| 192.168.10.105 | Robot-05 | Fanuc R-2000iC (Cell C) |
| 192.168.10.106 | Robot-06 | Kuka KR 60 (Cell C) |
| 192.168.10.107 | Robot-07 | Kuka KR 60 (Cell D) |
| 192.168.10.108 | Robot-08 | Kuka KR 60 (Cell D) |
| 192.168.10.109 | Robot-09 | Kuka KR 60 (Cell E) |
| 192.168.10.110 | Robot-10 | Kuka KR 60 (Cell E) |
| 192.168.10.200 | Switch-10 | Managed Switch Management IP |

## VLAN 20: PLCs (192.168.20.0/24)
**Gateway:** 192.168.20.1 (PLC Router LAN Interface)

| IP Address | Device ID | Description |
|------------|-----------|-------------|
| 192.168.20.1 | PLC-Router | Default Gateway |
| 192.168.20.101 | PLC-01 | Siemens S7-1500 (Master Cell A) |
| 192.168.20.102 | PLC-02 | Siemens S7-1500 (Slave Cell A) |
| 192.168.20.103 | PLC-03 | Siemens S7-1500 (Master Cell B) |
| 192.168.20.104 | PLC-04 | Allen-Bradley ControlLogix (Cell B) |
| 192.168.20.105 | PLC-05 | Allen-Bradley ControlLogix (Cell C) |
| 192.168.20.106 | PLC-06 | Allen-Bradley ControlLogix (Cell C) |
| 192.168.20.107 | PLC-07 | Allen-Bradley ControlLogix (Cell D) |
| 192.168.20.108 | PLC-08 | Allen-Bradley ControlLogix (Cell D) |
| 192.168.20.109 | PLC-09 | Allen-Bradley ControlLogix (Cell E) |
| 192.168.20.110 | PLC-10 | Omron NJ (Conveyor 1) |
| 192.168.20.111 | PLC-11 | Omron NJ (Conveyor 2) |
| 192.168.20.112 | PLC-12 | Omron NJ (Packaging) |

## VLAN 30: Cameras (192.168.30.0/24)
**Gateway:** 192.168.30.1 (Camera Router LAN Interface)

| IP Address | Device ID | Description |
|------------|-----------|-------------|
| 192.168.30.1 | Cam-Router | Default Gateway |
| 192.168.30.101 | Cam-01 | Cognex (Quality Check A) |
| 192.168.30.102 | Cam-02 | Cognex (Quality Check B) |
| 192.168.30.103 | Cam-03 | Cognex (Barcode Read) |
| 192.168.30.104 | Cam-04 | Keyence (Alignment A) |
| 192.168.30.105 | Cam-05 | Keyence (Alignment B) |
| 192.168.30.106 | Cam-06 | Keyence (Safety Zone) |
| 192.168.30.107 | Cam-07 | Basler (High Speed) |
| 192.168.30.108 | Cam-08 | Basler (High Speed) |
| 192.168.30.109 | Cam-09 | Basler (Overview) |
| 192.168.30.250 | NVR-01 | Network Video Recorder |

## VLAN 40: Engineering (192.168.40.0/24)
**Gateway:** 192.168.40.1 (Eng Router LAN Interface)
**DHCP Range:** 192.168.40.50 - 192.168.40.100

| IP Address | Device ID | Description |
|------------|-----------|-------------|
| 192.168.40.1 | Eng-Router | Default Gateway |
| 192.168.40.101 | ENG-LAP-01 | Reserved for Lead Engineer |
| 192.168.40.102 | ENG-LAP-02 | Reserved for Field Tech |
| DHCP Pool | Transient | For visiting consultants |
