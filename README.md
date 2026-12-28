# Enterprise WLAN Network Security

<p align="center">
  <strong>Secure Enterprise Wireless Network Design & Simulation</strong>
</p>

## 📌 Project Overview

This project presents the design and simulation of an Enterprise Wireless LAN (WLAN) infrastructure using Cisco Packet Tracer.

The main objective is to build a secure enterprise network with centralized wireless management, network segmentation, and multiple authentication mechanisms.

## 🏗️ Network Architecture

The topology includes two main environments:

### 1. Home Network
- Home Wireless Router
- Laptop, Smartphone and Tablet
- Cable Modem
- Internet Connectivity
- Dynamic DHCP Addressing

### 2. Enterprise Network
- Router (R1)
- Switch (SW1)
- Wireless LAN Controller (WLC)
- Lightweight Access Point (LAP)
- RADIUS Server
- Enterprise Administration PC
- Wireless Clients
- Web Server

## 🔧 Technologies & Protocols

| Technology | Description |
|---|---|
| VLAN | Network Segmentation |
| DHCP | Dynamic IP Address Allocation |
| WLC | Centralized Wireless Management |
| RADIUS | Authentication Server |
| WPA-PSK | Personal Wireless Security |
| WPA-Enterprise | Enterprise Wireless Authentication |
| IEEE 802.1X | Port-Based Network Access Control |
| SNMP | Network Monitoring |

## 🌐 VLAN Configuration

| VLAN | Network Purpose |
|---|---|
| VLAN 2 | Wireless Network – WPA-PSK |
| VLAN 5 | Enterprise Wireless – WPA-Enterprise |
| VLAN 100 | Network Management |

## 🔐 Security Features

- Wireless authentication using WPA-PSK.
- Enterprise authentication using WPA-Enterprise and RADIUS.
- Network segmentation using VLANs.
- Centralized wireless management through WLC.
- Dynamic IP addressing using DHCP.

## 🖥️ Network Topology

![Enterprise WLAN Topology](Network-Topology.png)

## 📁 Project Files

- `prj_WLAN.pka` – Cisco Packet Tracer project file.
- `Network-Topology.png` – Network architecture screenshot.

## 🛠️ Tools

- Cisco Packet Tracer

## 🎯 Learning Objectives

- Understand enterprise WLAN architecture.
- Configure and manage wireless networks.
- Implement VLAN-based network segmentation.
- Explore centralized wireless management.
- Understand RADIUS and 802.1X authentication.
- Study wireless network security mechanisms.

## 👨‍💻 Author

Networking & Cybersecurity Student

## 📚 Project Purpose

This project is part of my practical learning journey in Computer Networking and Cybersecurity, focusing on enterprise network infrastructure and wireless security.
