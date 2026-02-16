# Troubleshooting Guide

## 1. Common Issues & Solutions

### Issue: Engineering Laptop cannot ping PLC
**Symptoms**: `Request timed out` when pinging 192.168.20.101 from 192.168.40.101.
**Checklist**:
1.  **Check IP/Subnet**: Is Laptop IP in 192.168.**40**.x range?
2.  **Check Gateway**: Is Laptop Gateway set to 192.168.40.1?
3.  **Router Status**: Is the Core Router powered on?
4.  **Firewall Rules**: Check `router-configurations.md` - is the ACL blocking traffic?
5.  **VLAN Tagging**: Ensure the switch port connected to the laptop is assigned to VLAN 40.

### Issue: Robot Communication Loss
**Symptoms**: PLC signals "Robot Not Ready".
**Checklist**:
1.  Verify Robot Router (192.168.10.1) is reachable.
2.  Check physical cable at Robot Controller.
3.  Verify PLC and Robot are on correct VLANs (10 and 20).
4.  Check **Inter-VLAN Routing**: Can IP 192.168.20.101 (PLC) ping 192.168.10.101 (Robot)?

### Issue: Camera Lag / Frame Drop
**Symptoms**: Stuttering in video feed.
**Solution**:
1.  Check bandwith usage on VLAN 30.
2.  Ensure Cameras are NOT on the same VLAN as critical PLC Control traffic (VLAN 20).
3.  Verify IGMP Snooping is enabled on the Switch if using Multicast streams.

## 2. Using Ping & Traceroute
> For a full list of commands (IP, Routes, Ports), see: **[Linux Networking Cheat Sheet](linux-networking-commands.md)**

*   **Ping Loopback**: `ping 127.0.0.1` (Tests local NIC)
*   **Ping Gateway**: `ping 192.168.40.1` (Tests connection to router)
*   **Traceroute**: `tracert 192.168.10.101` (Windows) / `traceroute 192.168.10.101` (Linux)
    *   *Should show*: Hop 1 (Gateway 40.1) -> Hop 2 (Destination 10.101)

## 3. Disaster Recovery
If Router Fails:
1.  Retrieve backup config from `configs/` folder.
2.  Connect console cable to replacement router.
3.  Upload configuration.
4.  Verify VLAN database is restored.
