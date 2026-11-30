# CCNA — Day 54: Virtualization & Cloud

## Virtualization

Traditional servers commonly used a **one-to-one relationship between a physical server and an operating system**. This can waste CPU, RAM, storage, NIC capacity, space, power, and cooling because each physical server may be under-used.

**Virtualization** allows multiple operating systems to run independently on a single physical server. Each virtual system is a **VM (Virtual Machine)**.

A **hypervisor**, also called a **VMM (Virtual Machine Monitor)**, manages the physical hardware resources and allocates them to VMs.

---

## Type 1 and Type 2 Hypervisors

| Hypervisor | Description | Examples | Typical use |
| --- | --- | --- | --- |
| **Type 1** | Runs directly on the physical hardware | VMware ESXi, Microsoft Hyper-V | Data centers |
| **Type 2** | Runs as an application on a host operating system | VMware Workstation, Oracle VirtualBox | Personal/test systems |

A Type 1 hypervisor is also called a **bare-metal** or **native** hypervisor.

With a Type 2 hypervisor, the OS installed directly on the hardware is the **host OS**. An OS running inside a VM is a **guest OS**.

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

<br>
Virtualization provides several important benefits:

- **Partitioning:** multiple operating systems share one physical machine.
- **Isolation:** a fault in one VM does not directly affect the others.
- **Encapsulation:** VMs can be saved, copied, and moved as files.
- **Hardware independence:** VMs can be moved between compatible physical hosts.
- Fewer physical servers reduce hardware, space, power, and cooling costs.
- New servers can be deployed much faster as VMs than as new physical hardware.

Cisco **UCS** stands for **Unified Computing System**.

---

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

<br>
The vSwitch connects to one or more physical **NICs (Network Interface Cards)** in the server to reach the external network.

---

## Containers

A **container** is a software package containing an application and the dependencies it needs to run.

Unlike a VM, each container does **not** contain a complete guest operating system. Containers share the host OS and run through a **container engine**.

```text
VMs                              Containers

App     App                      App     App
 |       |                        |       |
Guest   Guest                  Container Engine
 OS      OS                        |
  \     /                       Host OS
 Hypervisor                       |
    |                          Hardware
 Hardware
```

<br>
Compared with VMs, containers are generally:

- smaller
- faster to start
- less demanding on CPU and RAM
- easier to move between compatible environments

VMs provide stronger isolation because each VM runs its own operating system.

**Docker Engine** is an example of a container engine. **Kubernetes** and **Docker Swarm** are examples of container orchestration platforms used to manage groups of containers.

---

## Traditional Infrastructure

Three common infrastructure approaches are:

- **On-premises:** the organization owns and operates the infrastructure on its own property.
- **Colocation:** the organization owns the equipment but places it in a third-party data center that provides facilities such as space, power, cooling, and physical security.
- **Cloud computing:** computing resources are provided as services over a network and can be rapidly provisioned and released.

---

## Cloud Computing Characteristics

Cloud computing has five key characteristics:

| Characteristic | Meaning |
| --- | --- |
| **On-demand self-service** | Resources can be provisioned when needed without requiring direct provider interaction |
| **Broad network access** | Services are available over the network through standard mechanisms |
| **Resource pooling** | Provider resources are shared among multiple customers |
| **Rapid elasticity** | Resources can quickly scale up or down |
| **Measured service** | Resource usage is monitored and measured |

Cloud services can reduce upfront cost, provide rapid global scaling, improve deployment speed and agility, reduce infrastructure-management work, and provide high availability options.

---

## Cloud Service Models

| Model | Meaning | Example |
| --- | --- | --- |
| **SaaS** | Software as a Service | Microsoft 365 |
| **PaaS** | Platform as a Service | AWS Lambda, Google App Engine |
| **IaaS** | Infrastructure as a Service | Amazon EC2, Google Compute Engine |

With **SaaS**, the provider delivers the complete application.

With **PaaS**, the provider supplies the platform needed to develop and run applications.

With **IaaS**, the provider supplies infrastructure such as virtual machines, storage, and networking while the customer manages more of the software stack.

---

## Cloud Deployment Models

| Model | Description |
| --- | --- |
| **Private cloud** | Cloud infrastructure used exclusively by one organization |
| **Community cloud** | Shared by organizations with common requirements or interests |
| **Public cloud** | Cloud services offered to customers over shared provider infrastructure |
| **Hybrid cloud** | Combination of two or more cloud models, commonly private and public |

An enterprise can connect to public cloud services through the **Internet**, an **IPsec VPN**, or a **private WAN connection**.

---

## VRF

**VRF** stands for **Virtual Routing and Forwarding**.

VRF allows a router or Layer 3 switch to maintain multiple separate routing tables, effectively creating multiple virtual routers on one physical device.

```text
             One physical router

        +-----------------------+
        | VRF BLUE | VRF RED    |
        | routes   | routes     |
        +-----------------------+
             isolated traffic
```

<br>
Only **Layer 3 interfaces** are assigned to VRFs. Traffic in one VRF is isolated from traffic in another unless **VRF leaking** is configured.

Because the routing tables are separate, different VRFs can use **overlapping IP address ranges**.

Basic VRF configuration:

```text
R1(config)# ip vrf BLUE
R1(config-vrf)# exit
R1(config)# interface g0/0
R1(config-if)# ip vrf forwarding BLUE
R1(config-if)# ip address 10.0.0.1 255.255.255.0
```

<br>
Applying `ip vrf forwarding` to an interface removes its existing IP address, so the IP address must be configured afterward.

Useful verification commands:

```text
show ip route vrf BLUE
ping vrf BLUE 10.0.0.2
```

This form of VRF without MPLS is commonly called **VRF-Lite**.
