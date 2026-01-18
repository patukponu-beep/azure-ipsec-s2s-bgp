# Site-to-Site IPsec Route-Based VPN (On-Prem Configuration – EVE-NG)

## Overview
This repository demonstrates the **on-premises Cisco configuration** required to establish a **route-based Site-to-Site IPsec VPN** to **Microsoft Azure** using BGP.

The lab is built using **EVE-NG** and focuses exclusively on the **on-prem side** of the VPN.  
Azure resources are treated as a remote peer and are **not included** in this repository.

---

## Network Topology

![On-Prem Hub and Spoke Topology](Network%20Topology/Network%20Diagram.png)

---

## Lab Environment

### On-Prem (Simulated)
- EVE-NG
- Cisco vIOS Router
- Cisco vIOS Switch

---

## Scope
- On-prem IPsec VPN configuration only
- Route-based VPN using Virtual Tunnel Interfaces (VTI)
- IKEv2 and IPsec configuration
- BGP-OSPF route redistribution
- Azure-compatible IPsec parameters
- No Azure portal or cloud-side configuration

---

## Key Concepts Demonstrated
- Route-based Site-to-Site VPN design
- Virtual Tunnel Interface (VTI) configuration
- IKEv2 Phase 1 setup
- IPsec Phase 2 setup
- Separation of routing and encryption
- Hybrid networking fundamentals

---

## VPN Design

- **VPN Type**: Site-to-Site  
- **VPN Mode**: Route-Based  
- **Tunneling Protocol**: IPsec over IKEv2  
- **Interface Type**: Virtual Tunnel Interface (VTI)  
- **Encryption**: AES  
- **Integrity**: SHA  
- **Key Exchange**: Diffie-Hellman  
- **Authentication**: Pre-Shared Key  

---

## Topology Description
- On-prem network simulated in EVE-NG
- Cisco vIOS router terminates the IPsec tunnel
- Tunnel interface represents the Azure VPN Gateway peer
- Routing is performed over the tunnel interface
- No policy-based interesting traffic is used

---

## Why Route-Based VPN
Route-based VPNs are preferred in modern hybrid environments because they:
- Scale better than policy-based VPNs
- Support dynamic routing
- Are required for Azure VPN Gateways
- Simplify expansion and troubleshooting

---

## Repository Contents
- Cisco vIOS router configuration
- Tunnel interface configuration
- IKEv2 and IPsec profiles
- Lab notes and observations

---

## Requirements
- EVE-NG installed and running
- Cisco vIOS images
- Understanding of IPsec and routing

---

## Notes
- Azure-side configuration is intentionally omitted
- Configuration is designed to be Azure-compatible
- This lab is for learning and demonstration purposes

---

## 📧 Contact

- **Author**: Patrick Ukponu
- Network Engineer|CCNP Enterprise|Cyber Security Specialist|
- **LinkedIn**: https://www.linkedin.com/in/patrick-u-78a001176/
- **Email**: pat.ukponu@gmail.com