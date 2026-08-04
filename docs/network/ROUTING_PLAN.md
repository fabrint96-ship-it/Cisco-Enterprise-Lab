# ROUTING_PLAN.md

# Routing Plan

## Purpose

This document defines the routing architecture, routing strategy and routing implementation roadmap used throughout Cisco Enterprise Lab.

Its purpose is to establish a consistent and scalable routing design that supports practical learning, enterprise networking concepts and future laboratory expansion.

The routing architecture is designed to evolve progressively while maintaining compatibility with previous releases and preserving a structured learning path.

---

# Routing Objectives

The routing architecture has been designed to achieve the following objectives:

* Learn enterprise routing using physical Cisco equipment.
* Understand routing fundamentals before advanced technologies.
* Build a modular and scalable routing infrastructure.
* Separate routing responsibilities from switching.
* Maintain consistent routing documentation.
* Support future enterprise technologies.
* Provide reproducible laboratory scenarios.

---

# Routing Architecture

The laboratory uses a hierarchical routing model.

```text
                    Enterprise Network

                         Management
                              │
                              │
                      +---------------+
                      | Management PC |
                      +-------+-------+
                              │
                        Console / SSH
                              │
                    +---------+---------+
                    |                   |
               +----+----+         +----+----+
               |    R1    |---------|    R2    |
               +----+----+         +----+----+
                    |                   |
                    +---------+---------+
                              │
                    +---------+---------+
                    |                   |
                  SW1-----------------SW2
```

The routing infrastructure is intentionally simple during the initial releases and will gradually evolve into a complete enterprise routing environment.

---

# Routing Roles

## R1 — Primary Enterprise Router

### Responsibilities

* Primary gateway
* Inter-VLAN Routing
* DHCP Server
* NAT/PAT
* Default Route
* Enterprise Services
* Network Management

---

## R2 — Secondary Enterprise Router

### Responsibilities

* Routing laboratory
* Dynamic routing experiments
* OSPF implementation
* Static routing scenarios
* Redundancy simulations
* WAN simulation

---

# Routing Evolution

The routing implementation is divided into multiple stages.

---

## Stage 1 — Basic Connectivity

Objectives:

* Interface configuration
* IP addressing
* Basic reachability
* Default gateway concepts

Technologies:

* IPv4
* Interface configuration
* Ping
* Traceroute

Release:

EP-01

---

## Stage 2 — Static Routing

Objectives:

* Static routes
* Default routes
* Floating static routes

Technologies:

* Static Routing
* Administrative Distance

Release:

EP-05

---

## Stage 3 — Dynamic Routing

Objectives:

* Dynamic route learning
* Route convergence
* Neighbor relationships

Technologies:

* OSPFv2

Release:

EP-05

---

## Stage 4 — Enterprise Routing

Objectives:

* Route summarization
* Multi-router environments
* Redundant paths
* Route optimization

Technologies:

* OSPF Areas (future)
* Route Summarization
* Default Information Originate

Future Release

---

## Stage 5 — Advanced Routing

Future technologies may include:

* IPv6 Routing
* OSPFv3
* Policy-Based Routing (PBR)
* Route Redistribution
* Equal Cost Multi-Path (ECMP)

---

# Routing Design Principles

The routing implementation follows these principles.

---

## Simplicity

The routing topology should remain easy to understand.

Complexity is introduced only when previous concepts have been fully validated.

---

## Incremental Learning

Every routing technology depends on previously completed episodes.

No advanced routing feature is introduced before mastering routing fundamentals.

---

## Scalability

The routing architecture must support:

* Additional routers
* Additional networks
* Additional VLANs
* Additional services

without requiring architectural redesign.

---

## Reproducibility

Every routing scenario must be reproducible using the documentation provided within this repository.

---

## Documentation First

Every routing implementation must include:

* Configuration
* Verification
* Troubleshooting
* Documentation
* Backup

before the episode is considered complete.

---

# Routing Technologies

The following technologies are planned.

| Technology            | Planned | Status  |
| --------------------- | ------- | ------- |
| IPv4                  | Yes     | Planned |
| Static Routing        | Yes     | Planned |
| Default Route         | Yes     | Planned |
| Floating Static Route | Yes     | Planned |
| Inter-VLAN Routing    | Yes     | Planned |
| OSPFv2                | Yes     | Planned |
| IPv6 Routing          | Future  | Planned |
| OSPFv3                | Future  | Planned |
| Policy-Based Routing  | Future  | Planned |
| Route Redistribution  | Future  | Planned |

---

# Routing Verification

Every routing implementation must be validated using appropriate verification procedures.

Typical verification includes:

* Interface status
* IP addressing
* Routing table
* Neighbor relationships
* Reachability tests
* End-to-end connectivity
* Default route validation

Verification commands will be documented within each laboratory episode.

---

# Routing Troubleshooting

Each routing episode includes troubleshooting exercises covering:

* Incorrect IP addressing
* Missing routes
* Incorrect subnet masks
* Down interfaces
* Routing loops
* Missing default routes
* OSPF neighbor failures
* Route advertisement problems

The objective is to develop systematic troubleshooting skills using real Cisco equipment.

---

# Future Expansion

The routing architecture has been designed to support future technologies without structural modifications.

Possible future additions include:

* Multi-area OSPF
* Dual-stack IPv4/IPv6
* GRE Tunnels
* IPsec VPN
* DMVPN
* High Availability
* WAN Failover
* SD-WAN concepts
* MPLS fundamentals

These technologies will be introduced in dedicated future releases following the same episode-based methodology.

---

# Related Documentation

This document should be read together with:

* `NETWORK_TOPOLOGY.md`
* `IP_ADDRESSING_PLAN.md`
* `VLAN_PLAN.md`
* `SERVICES_PLAN.md`
* `LAB_ARCHITECTURE.md`
* `PRODUCT_PRINCIPLES.md`

Together, these documents define the complete logical network design of Cisco Enterprise Lab.

---

# Change History

| Version | Date    | Description                                              |
| ------- | ------- | -------------------------------------------------------- |
| v0.1.0  | 2026-08 | Initial routing architecture and implementation roadmap. |
