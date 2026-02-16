# Security Design Plan

This security plan follows IEC 62443 standard principles for industrial control systems (ICS).

## 1. Network Segmentation (Defense in Depth)

We utilize the **Purdue Model** inspired segmentation:

### Level 3: Operation Support (VLAN 50)
*   SCADA Servers, Historians.
*   Security: Patch management, Antivirus, Active Directory integration.

### Level 2: Control Network (VLAN 20, 10)
*   PLCs, HMIs, Robots.
*   Security: **Strict Isolation**. No direct Internet access. All traffic is explicitly whitelisted.

### Level 1: Field Devices (VLAN 30)
*   Sensors, Cameras, IO Blocks.
*   Security: Physical port security (MAC Filtering).

## 2. Device Isolation Strategy & Firewall Matrix

| Source Zone | Destination Zone | Protocol | Action | Reason |
|-------------|------------------|----------|--------|--------|
| Robots (V10)| Internet | Any | **DROP** | Prevent malware command/control. |
| Cameras (V30)| Internet | Any | **DROP** | Prevent video leakage. |
| Engineering (V40) | PLCs (V20) | TCP 102 (S7), 44818 (EIP) | **ALLOW** | Programming access. |
| Engineering (V40) | Robots (V10) | TCP 80, 22 | **ALLOW** | Robot config access. |
| PLCs (V20) | Robots (V10) | PROFINET / EtherNet/IP | **ALLOW** | Operations control. |
| WAN | Any Internal | Any | **DROP** | Default deny policy. |

## 3. Industrial Cybersecurity Best Practices

1.  **Change Defaultpasswords**: All PLCs, Cameras, and Robots MUST have default passwords changed immediately upon commissioning.
2.  **Disable Unused Ports**: All unused physical Ethernet ports on switches/routers must be administratively verified 'down'.
3.  **VPN Access**: Remote access for vendors (e.g., Fanuc/Siemens support) must be via a secure VPN into a Jump Host (VLAN 40), utilizing Multi-Factor Authentication (MFA). Direct RDP/VNC to machines is forbidden.
4.  **Backups**:
    *   Router Configs: Backed up weekly.
    *   PLC Programs: Backed up daily to Engineering Server (VLAN 50).
5.  **Firmware Vetting**: Do not auto-update industrial firmware. Test in a sandbox (VLAN 40) before deploying to production cells.

## 4. Physical Security
*   Cabinets containing PLCs and Routers must be locked.
*   No exposed Ethernet ports in public areas; use lockable port blockers.
