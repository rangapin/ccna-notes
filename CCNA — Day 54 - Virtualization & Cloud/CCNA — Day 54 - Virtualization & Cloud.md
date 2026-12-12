# CCNA — Day 54: Virtualization & Cloud

## Virtualization

Traditional servers commonly used a **one-to-one relationship between a physical server and an operating system**.

This can waste CPU, RAM, storage, NIC capacity, space, power, and cooling because each physical server may be under-used.

**Virtualization** allows multiple operating systems to run independently on a single physical server.

Each virtual system is a **VM (Virtual Machine)**.

A **hypervisor**, also called a **VMM (Virtual Machine Monitor)**, manages the physical hardware resources and allocates them to VMs.

## Type 1 and Type 2 Hypervisors

| Hypervisor | Description | Examples | Typical use |
| --- | --- | --- | --- |
| **Type 1** | Runs directly on the physical hardware | VMware ESXi, Microsoft Hyper-V | Data centers |
| **Type 2** | Runs as an application on a host operating system | VMware Workstation, Oracle VirtualBox | Personal/test systems |

A Type 1 hypervisor is also called a **bare-metal** or **native** hypervisor.

With a Type 2 hypervisor, the OS installed directly on the hardware is the **host OS**.

An OS running inside a VM is a **guest OS**.

```text
Type 1                         Type 2

VM     VM     VM               VM       VM
 |      |      |                |        |
Hypervisor                   Hypervisor
 |                              |
Hardware                     Host OS
                                |
                             Hardware
```

## Why virtualise?

| Benefit | Practical meaning |
| --- | --- |
| **Partitioning** | Multiple operating systems share one physical machine |
| **Isolation** | A fault in one VM doesn’t directly affect the others |
| **Encapsulation** | Save, copy or move VMs as files |
| **Hardware independence** | Move VMs between compatible physical hosts |

Fewer physical servers reduce hardware, space, power and cooling costs.

Deploying a VM is also faster than installing a new physical server.

Cisco **UCS** stands for **Unified Computing System**.

## Virtual Networking

VMs connect to each other and to external networks through a **virtual switch (vSwitch)** running on the hypervisor.

Like a physical switch, a vSwitch can use **access ports, trunk ports, and VLANs** to separate traffic at Layer 2.

```text
VM1 VLAN10 ----\
                \
VM2 VLAN10 ------ vSwitch ---- Physical NIC ---- Physical network
                /
VM3 VLAN20 ----/
```

The vSwitch connects to one or more physical **NICs (Network Interface Cards)** in the server to reach the external network.

## Containers

A **container** is a software package containing an application and the dependencies it needs to run.

### VM vs container

| Feature | Virtual machine | Container |
| --- | --- | --- |
| Operating system | Own guest OS | Shares the host OS kernel |
| Managed by | Hypervisor | Container engine |
| CPU and RAM needs | Generally higher | Generally lower |
| Size and startup | Larger and slower | Smaller and faster |
| Isolation | Generally stronger | Shares more with the host |

**Homelab example:** Proxmox runs a Debian VM. Docker inside Debian runs Grafana and Prometheus as separate containers. Both use the Debian kernel. Restarting Grafana leaves Prometheus running, but rebooting the VM interrupts both.

**Docker Engine** runs containers.

**Kubernetes** and **Docker Swarm** orchestrate groups of containers.

## Traditional Infrastructure

Three common infrastructure approaches are:

- **On-premises:** the organization owns and operates the infrastructure on its own property.
- **Colocation:** the organization owns the equipment but places it in a third-party data center that provides facilities such as space, power, cooling, and physical security.
- **Cloud computing:** computing resources are provided as services over a network and can be rapidly provisioned and released.

## Cloud Computing Characteristics

Cloud computing has five key characteristics:

| Characteristic | Meaning |
| --- | --- |
| **On-demand self-service** | Resources can be provisioned when needed without requiring direct provider interaction |
| **Broad network access** | Services are available over the network through standard mechanisms |
| **Resource pooling** | Provider resources are shared among multiple customers |
| **Rapid elasticity** | Resources can quickly scale up or down |
| **Measured service** | Resource usage is monitored and measured |

Cloud services can reduce upfront costs and infrastructure management work.

They also offer rapid deployment, global scaling and high availability options.

## Cloud service models

**What does the provider supply?**

| Model | Provider supplies | Examples |
| --- | --- | --- |
| **SaaS** — Software as a Service | A complete application | Microsoft 365 |
| **PaaS** — Platform as a Service | A platform for developing and running applications | AWS Lambda, Google App Engine |
| **IaaS** — Infrastructure as a Service | VMs, storage and networking | Amazon EC2, Google Compute Engine |

> **Memory aid:** Count what you manage. **IaaS** starts at the OS, **PaaS** at your application, **SaaS** at using and configuring the finished software.

With IaaS, the customer manages more of the software stack.

## Cloud Deployment Models

| Model | Description |
| --- | --- |
| **Private cloud** | Cloud infrastructure used exclusively by one organization |
| **Community cloud** | Shared by organizations with common requirements or interests |
| **Public cloud** | Cloud services offered to customers over shared provider infrastructure |
| **Hybrid cloud** | Combination of two or more cloud models, commonly private and public |

An enterprise can connect to public cloud services through the **Internet**, an **IPsec VPN**, or a **private WAN connection**.

## VRF

**VRF** stands for **Virtual Routing and Forwarding**.

VRF allows a router or Layer 3 switch to maintain multiple separate routing tables, effectively creating multiple virtual routers on one physical device.

**Example:** BLUE and RED both contain `10.0.0.2`. A packet arriving on an interface in BLUE uses BLUE’s routing table. The identical address in RED can identify a completely different host.

Only **Layer 3 interfaces** are assigned to VRFs.

Traffic in one VRF is isolated from traffic in another unless **VRF leaking** is configured.

Because the routing tables are separate, different VRFs can use **overlapping IP address ranges**.

### Configure VRF BLUE

**Assign the VRF first, then configure the IP address.**

Applying `ip vrf forwarding` removes any existing IP address on that interface.

```text
R1(config)# ip vrf BLUE
R1(config-vrf)# exit
R1(config)# interface g0/0
R1(config-if)# ip vrf forwarding BLUE
R1(config-if)# ip address 10.0.0.1 255.255.255.0
```

### Verify

| Privileged EXEC command | Purpose |
| --- | --- |
| `show ip route vrf BLUE` | Read BLUE’s routing table |
| `ping vrf BLUE 10.0.0.2` | Test reachability using BLUE’s routing table |

A plain `ping 10.0.0.2` uses the global table by default, so it can fail even when the VRF-specific ping works.

This form of VRF without MPLS is commonly called **VRF-Lite**.
