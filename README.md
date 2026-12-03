# Multi-Area OSPF Routing Lab

A Cisco Packet Tracer networking lab demonstrating Multi-Area OSPF architecture, Area Border Router (ABR), Autonomous System Boundary Router (ASBR), and static routing configuration.

## Overview

This project explores advanced OSPF routing concepts using Cisco Packet Tracer. The network is divided into multiple OSPF areas to demonstrate hierarchical routing and routing information exchange.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- OSPF
- Multi-Area OSPF
- ABR (Area Border Router)
- ASBR (Autonomous System Boundary Router)
- Static Routing
- IPv4 Routing

## Lab Objectives

- Configure OSPF across multiple areas
- Implement Area Border Routers (ABR)
- Configure an Autonomous System Boundary Router (ASBR)
- Configure static routes using `ip route`
- Understand routing between multiple OSPF areas
- Verify OSPF neighbors and routing tables

## Key Configurations

- Multi-Area OSPF configuration
- OSPF Area segmentation
- ABR configuration
- ASBR configuration
- Static route configuration
- Dynamic routing verification

## Verification

The following commands can be used to inspect and verify the network:

```cisco
show ip ospf neighbor
show ip ospf
show ip route
show ip protocols
show ip route ospf
show running-config
```

## Project File

`OSPF.pkt` — Cisco Packet Tracer simulation containing the Multi-Area OSPF topology and routing configurations.

## How to Run

1. Download or clone this repository.
2. Open `OSPF.pkt` using Cisco Packet Tracer.
3. Explore the OSPF areas and router configurations.
4. Verify routing tables and OSPF neighbor relationships.

## Purpose

This lab was created to develop practical networking skills in advanced OSPF configuration, hierarchical routing, and static route integration.

---

**Tools:** Cisco Packet Tracer  
**Topics:** Multi-Area OSPF, ABR, ASBR, Static Routing, Dynamic Routing
