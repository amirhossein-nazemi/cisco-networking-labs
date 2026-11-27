# VLAN & Inter-VLAN Routing Lab

## Overview

A hands-on Cisco networking lab focused on VLAN configuration, 802.1q trunking, and inter-VLAN routing using Router-on-A-Stick.

## Lab Environment

- Cisco Packet Tracer
- Cisco Router
- Cisco 2960 Switch
- 10 PCs
- 2 IP Phones

## Network Design

| VLAN |    Name    | Network        |
|------|------------|----------------|
|  10  |    Sales   | 172.29.10.0/24 |
|  20  | Management | 172.29.20.0/24 |
|  30  |  Accouning | 172.29.30.0/24 |
|  40  |   Voice    | 172.29.40.0/24 |

## 🗺️ Network Topology

The topology consists of one Cisco router, one Cisco 2960 switch, ten PCs, and two IP phones.

Four VLANs are used to separate Sales, Management, Accounting, and Voice traffic.

![Network_Topology](Topology.png)

## Learning Objectives

- Configure VLANs
- Assign access ports
- Configure an 802.1Q trunk
- Implement Router-on-A-Stick
- Verify Inter-VLAN connectivity
- Troubleshoot common issues

## 📦 Lab Files

- [Download_Packet_Tracer_Lab](packet-tracer/inter-vlan-routing.pkt)
- [Router_Configuration](configs/R1.txt)
- [Switch_Configuration](configs/SW1.txt)

## ✅ Verification & Testing

The following tests were performed:

- VLANS 10, 20, 30, and 40 were configured.
- The 802.1Q trunk was verified on Gi0/1.
- Router subinterfaces were verified as up/up.
- Inter-VLAN connectivity was tested.

## VLAN Configuration

![VLAN_COnfiguration](screenshots/vlan-configuration.png)

## Trunk Verification

![Trunk_Verification](screenshots/trunk-Verification.png)

## Inter-VLAN Connectivity

**Accounting to Sales:**

![Accounting_to_Sales](screenshots/Accounting-to-Sales.png)

**Sales to Management:**

![Sales_to_Management](screenshots/Sales-to-Management.png)
