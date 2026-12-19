# Virtualization, Cloud, Containers and VRF

## 1. Server virtualization

A **virtual machine (VM)** emulates a computer, running its own guest operating system. A **hypervisor** allocates the physical host's CPU, memory, storage and network resources to VMs.

| Hypervisor | Runs on | Examples |
| --- | --- | --- |
| Type 1 (bare metal) | Physical hardware | VMware ESXi, Hyper-V, KVM/Proxmox |
| Type 2 (hosted) | Host operating system | VirtualBox, VMware Workstation |

A virtual NIC connects a VM to a virtual switch, which can bridge traffic to a physical NIC or keep it within the host. VLANs can separate VM traffic. Cisco UCS is a server platform used in data centers.

## 2. Cloud computing

Cloud services provide pooled computing resources on demand.

Five essential characteristics:

- On-demand self-service
- Broad network access
- Resource pooling
- Rapid elasticity (scale up/down)
- Measured service (usage tracked)

| Service model | Provider manages | Customer manages |
| --- | --- | --- |
| IaaS | Hardware, virtualization | OS, applications and data |
| PaaS | Infrastructure, OS, runtime | Applications and data |
| SaaS | Application and underlying platform | Usage, configuration and customer data |

Examples: cloud VM (IaaS), managed app runtime (PaaS), hosted email (SaaS).

| Deployment | Meaning |
| --- | --- |
| Public | Shared provider infrastructure |
| Private | Dedicated to one organization |
| Community | Shared by organizations with common requirements |
| Hybrid | Integrated combination of cloud environments |

Cloud can shift spending from capital expenditure (CapEx) to operational expenditure (OpEx). Connect via Internet/VPN or dedicated private provider connectivity.

## 3. Containers

A **container** packages an application and its dependencies in an isolated environment while sharing the host OS kernel.

| VM | Container |
| --- | --- |
| Separate guest OS/kernel | Shared host kernel |
| More resource overhead | Generally smaller and faster to start |
| Hypervisor | Container engine, e.g. Docker |

In a homelab, a Debian VM on Proxmox can itself run several Docker containers. Docker packages/runs containers; Kubernetes and Docker Swarm orchestrate deployments across hosts.

## 4. VRF

**Virtual Routing and Forwarding (VRF)** creates independent routing tables on the same Layer 3 device.

A VLAN separates Layer 2 broadcast domains. A VRF separates Layer 3 routing domains. Two customers can use identical IP networks without conflicting routes.

```
R1(config)# ip vrf CUSTOMER_A
R1(config-vrf)# exit
R1(config)# ip vrf CUSTOMER_B
R1(config-vrf)# exit
R1(config)# interface g0/0
R1(config-if)# ip vrf forwarding CUSTOMER_A
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface g0/1
R1(config-if)# ip vrf forwarding CUSTOMER_B
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
```

Assign the VRF **before** the IP address: `ip vrf forwarding` removes an existing interface IP.

```
show ip vrf
show ip route vrf CUSTOMER_A
show ip route vrf CUSTOMER_B
ping vrf CUSTOMER_A 192.168.1.10
```

Traffic cannot normally cross VRFs without an explicit route-leaking mechanism. The global routing table is separate from the VRF tables.
