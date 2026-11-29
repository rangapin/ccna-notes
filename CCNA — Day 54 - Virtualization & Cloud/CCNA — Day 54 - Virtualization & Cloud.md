# Day 54 — Virtualization & Cloud

## Virtual Machines and Containers

A **hypervisor** allocates physical CPU, memory, storage and network resources to virtual machines. Each **VM** runs a guest operating system. VMs provide isolation and can be moved between compatible hosts.

| Hypervisor | Runs on | Examples |
| --- | --- | --- |
| Type 1 | Physical host directly | VMware ESXi, Microsoft Hyper-V |
| Type 2 | An existing host operating system | VirtualBox, VMware Workstation |

A **virtual NIC** connects a VM to a virtual switch. The virtual switch can connect VMs to each other and use a physical NIC as an uplink. **Containers** package applications and dependencies and typically share the host OS kernel.

## Cloud Computing

Cloud computing combines **on-demand self-service**, **broad network access**, **resource pooling**, **rapid elasticity** and **measured service**.

| Service model | Provider supplies | Customer focuses on |
| --- | --- | --- |
| IaaS | Compute, storage and networking | OS, applications and data |
| PaaS | Managed runtime or application platform | Application code and data |
| SaaS | Complete application | Use, data and permitted settings |

A **public cloud** serves customers on shared provider infrastructure. **Private cloud** serves one organisation. **Community cloud** serves organisations with shared requirements. **Hybrid cloud** connects distinct cloud environments. In **colocation**, the organisation owns its equipment and a third party provides the facility.

## Virtual Routing and Forwarding

**VRF** gives one device separate routing and forwarding tables. It can separate tenants with overlapping IP ranges. Each interface belongs to its assigned routing context.

```text
R1(config)# ip vrf BLUE
R1(config-vrf)# exit
R1(config)# interface g0/0
R1(config-if)# ip vrf forwarding BLUE
R1(config-if)# ip address 10.0.0.1 255.255.255.0
R1(config-if)# no shutdown
```

This is classic IOS IPv4 syntax. Assign the VRF first because changing membership can remove the existing IP address. Check with `show ip vrf` and `show ip route vrf BLUE`.
