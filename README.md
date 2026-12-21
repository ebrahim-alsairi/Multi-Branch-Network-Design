# Multi-Branch Network Design

A Cisco Packet Tracer network that connects a Kuala Lumpur headquarters with branches in Penang, Malacca and Johor Bahru. It covers VLAN segmentation, dynamic routing, gateway redundancy, wireless, IoT and access-layer security.

Built as a university group assignment at Asia Pacific University (APU), Malaysia.

**My part:** Ebrahim Al Sairi configured the Malacca branch. Group members built the other sites.

## Topology

```mermaid
graph TD
    MR["Main-Router"]
    KL["Kuala Lumpur HQ<br/>KL-HQ-RTR01"]
    PEN["Penang<br/>PEN-R1"]
    MAL["Malacca<br/>Router1"]
    JB2["Johor Bahru<br/>JB-R2"]
    JB1["Johor Bahru<br/>JB-R1"]

    MR ---|200.100.20.12/30| KL
    MR ---|200.100.20.4/30| PEN
    MR ---|200.100.20.0/30| MAL
    MR ---|200.100.20.8/30| JB2
    KL ---|200.100.10.8/30| PEN
    KL ---|200.100.10.0/30| MAL
    KL ---|200.100.10.4/30| JB2
    JB2 ---|HSRP on the branch LAN| JB1
```

Each branch has a serial link to headquarters and a second one to Main-Router, which gives it two paths into the WAN.

## Objectives

- Give every department its own VLAN and subnet.
- Route between all sites with OSPF.
- Keep the Johor Bahru gateways available if one router fails.
- Protect access ports against unauthorised devices.

## Addressing plan

All LAN subnets use a /28 mask (255.255.255.240).

| Site | VLAN | Purpose | Network |
| --- | --- | --- | --- |
| Kuala Lumpur | 10 | Management | 192.168.10.0 |
| Kuala Lumpur | 20 | HR | 192.168.10.16 |
| Kuala Lumpur | 30 | Design | 192.168.10.32 |
| Penang | 40 | Finance | 192.168.20.0 |
| Penang | 50 | Research and development | 192.168.20.16 |
| Penang | 60 | Delivery | 192.168.20.32 |
| Penang | 99 | Wireless controller and management | 192.168.20.48 |
| Penang | 10 | Wireless clients | 192.168.20.64 |
| Malacca | 10 | Management | 192.168.30.0 |
| Malacca | 70 | Development | 192.168.30.16 |
| Johor Bahru | 80 | Server farm | 203.0.113.0 |
| Johor Bahru | 85 | Wireless | 192.168.40.32 |
| Johor Bahru | 90 | IT | 192.168.40.16 |
| Johor Bahru | 95 | IoT | 192.168.40.48 |

## Features

| Feature | Where it is configured |
| --- | --- |
| Router-on-a-stick inter-VLAN routing | All four sites |
| OSPF, area 0 | All routers |
| EtherChannel with LACP | All four sites |
| HSRP gateway redundancy | Johor Bahru, between JB-R1 and JB-R2 |
| DHCP pools on the router | Penang, Malacca and Johor Bahru |
| IPv6 addressing and DHCPv6 | Penang and Johor Bahru |
| OSPFv3 for IPv6 | Johor Bahru |
| Port security and DHCP snooping | Penang and Johor Bahru switches |
| PortFast with BPDU Guard | Access ports at several sites |
| SSH-only remote access | Johor Bahru |
| Wireless LAN controllers and access points | Penang and Johor Bahru |
| Server farm with web, DNS, FTP, TFTP, mail and NTP servers | Johor Bahru |
| IoT sensors and actuators, including RFID, motion and smoke | Johor Bahru |

## Equipment

- 6 Cisco 2911 routers
- 12 Cisco 2960 switches and 1 Cisco 3650 multilayer switch
- 2 wireless LAN controllers
- 10 servers, more than 50 PCs and laptops, printers and IoT devices

## Files

| File | Contents |
| --- | --- |
| `Multi-Branch-Network-Design.pkt` | The complete Packet Tracer project, including all device configurations |

## How to open it

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer). The file was saved with version 9.0, so older versions may not open it.
2. Download `Multi-Branch-Network-Design.pkt` and open it.
3. Wait for the links to turn green while spanning tree and OSPF converge.

Some checks to try from a router's command line:

```text
show ip ospf neighbor
show ip route ospf
show standby brief        (JB-R1 and JB-R2)
```

And from a switch:

```text
show etherchannel summary
show port-security
show ip dhcp snooping
```

## Security note

The passwords in the device configurations are lab values for this simulation only.

## Future improvements

- Use SSH instead of Telnet at every site.
- Extend IPv6 to Kuala Lumpur and Malacca.
- Add access control lists between departments.
- Give Malacca a second router so that its HSRP setup has a standby.

## Authors

**Ebrahim Al Sairi**, Cybersecurity undergraduate at Asia Pacific University (APU), Malaysia, with assignment group members

[GitHub](https://github.com/ebrahim-alsairi) · [LinkedIn](https://linkedin.com/in/ebrahim-al-siri-3a5a8b41b)
