# CCNA — Day 63: Ansible, Puppet, Chef & Terraform

## Configuration Drift

**Configuration drift** occurs when individual changes made over time cause a device's configuration to move away from the organization's approved standard configuration.

For example, 20 switches should use the same NTP server. During troubleshooting, someone changes one switch and forgets to restore it. That switch has **drifted**. A configuration tool can compare its settings with the template and restore the intended server.

---

## Configuration Provisioning

**Configuration provisioning** is the process of applying configuration changes to devices, including configuring new devices.

Manually connecting to devices one by one does not scale well. Configuration-management tools can generate and apply changes across many devices and verify compliance with standard configurations.

Two important concepts are **templates** and **variables**.

```text
Template                       Variables

hostname {{hostname}}          hostname: R1
interface G0/0                 address: 192.168.1.1
 ip address {{address}}        mask: 255.255.255.0
            {{mask}}
        \                         /
         \                       /
          ---- Final config -----
```

---

## Configuration Management Tools

Three configuration-management tools are especially relevant:

- **Ansible**
- **Puppet**
- **Chef**

They can be used to:

- generate configurations for large numbers of devices
- make network-wide or targeted configuration changes
- check configurations for compliance
- compare devices or configuration versions

---

## Ansible

**Ansible** is a configuration-management tool written in **Python**.

It is **agentless**, meaning no special Ansible software is required on the managed network devices.

The Ansible server is called the **control node**. It uses **SSH** to connect to managed devices and uses a **push model** to send changes to them.

```text
Ansible Control Node
        |
       SSH
        |
   Push configuration
        |
 Managed Devices
```

### Ansible files

| File | Purpose | Format |
| --- | --- | --- |
| **Playbook** | Defines automation tasks and actions | YAML |
| **Inventory** | Lists managed devices and their properties | INI, YAML, or other formats |
| **Template** | Configuration template containing variables | Jinja2 |
| **Variables** | Defines values substituted into templates | YAML |

---

## Puppet

**Puppet** is a configuration-management tool written in **Ruby**.

Puppet is typically **agent-based**, meaning a Puppet agent is installed on each managed device. It can also operate with an external proxy agent for devices that do not support a native Puppet agent.

The Puppet server is called the **Puppet master**.

Puppet uses a **pull model**: managed clients request their configuration from the Puppet master.

```text
Puppet Master
     ^
     | HTTPS / REST API
     | TCP 8140
     |
Managed Devices
    pull
```

<br>
Puppet uses a proprietary language commonly called **Puppet DSL**.

Important Puppet files include:

- **Manifest:** defines the desired configuration state of a device.
- **Templates:** help generate manifests for individual devices.

---

## Chef

**Chef** is a configuration-management tool written in **Ruby**.

Chef is **agent-based** and uses a **pull model**. Managed systems communicate with the Chef server using **HTTPS**, and TCP port **10002** is an important Chef port in this material.

Chef files use a **DSL (Domain-Specific Language)** based on Ruby.

| Chef component | Function |
| --- | --- |
| **Resource** | Configuration object managed by Chef |
| **Recipe** | Logic and actions performed on resources |
| **Cookbook** | Collection of related recipes |
| **Run-list** | Ordered list of recipes executed to reach the desired state |

---

## Infrastructure as Code

**IaC** stands for **Infrastructure as Code**.

IaC is the practice of provisioning and managing infrastructure such as servers, networks, and cloud resources using machine-readable configuration files rather than manual procedures.

Ansible, Puppet, Chef, and Terraform are all IaC tools, but they focus on different parts of the infrastructure lifecycle.

```text
Provision infrastructure          Configure infrastructure
      Terraform            --->   Ansible / Puppet / Chef
```

---

## Configuration Management vs Provisioning

**Configuration-management tools** such as Ansible, Puppet, and Chef primarily manage existing infrastructure: installing software, changing settings, configuring devices, and maintaining the desired state.

**Provisioning tools** such as Terraform primarily create, modify, and delete infrastructure resources.

---

## Mutable vs Immutable Infrastructure

| Approach | Description | Typical tools |
| --- | --- | --- |
| **Mutable** | Existing infrastructure is changed after deployment | Ansible, Puppet, Chef |
| **Immutable** | Changes are made by replacing resources with new versions | Terraform |

Immutable deployments reduce configuration drift because each replacement starts from a predefined state.

---

## Procedural vs Declarative

A **procedural**, or **imperative**, approach defines the explicit steps and order required to reach the desired result.

A **declarative** approach defines the desired final state and allows the tool to determine how to reach it.

| Approach | Focus | Tools in this material |
| --- | --- | --- |
| **Procedural** | How to make the change | Ansible, Chef |
| **Declarative** | What the final state should be | Puppet, Terraform |

---

## Terraform

**Terraform** is an open-source IaC tool developed by HashiCorp. It is primarily used for **infrastructure provisioning**.

Terraform can provision infrastructure on platforms called **providers**, including cloud platforms and other infrastructure systems.

Terraform is:

- **agentless**
- based on a **push model**
- primarily **declarative**
- associated with **immutable infrastructure**

Terraform communicates with providers through their APIs.

---

## Terraform Components

| Component | Purpose |
| --- | --- |
| **Terraform Core** | Main software that reads configurations and coordinates provider actions |
| **Configuration files** | Define the desired infrastructure state |
| **State file** | Maps configured resources to real objects and stores their last known attributes |
| **Providers** | Plugins/interfaces used to manage infrastructure platforms |

Terraform Core is written in **Go**. Terraform configuration files use **HCL (HashiCorp Configuration Language)**.

---

## Terraform Workflow

Suppose a lab needs two identical VMs and Terraform already manages one.

| Stage | What happens |
| --- | --- |
| Write | Change the desired VM count from one to two in the configuration. |
| `terraform plan` | Compare the desired configuration with state and provider information. Expect **1 to add, 0 to change, 0 to destroy**. |
| `terraform apply` | Review the proposed actions, approve them and let the provider create the second VM. Terraform updates state. |

With no further changes, another plan should report **no changes**. If the plan proposes replacing the first VM, check why before applying it.

## Ansible vs Puppet vs Chef vs Terraform

All four tools support **Infrastructure as Code (IaC)**. Terraform typically provisions a VM. Ansible, Puppet or Chef can then install Nginx and manage its configuration.

### How they work

| Tool | Approach | Model | Architecture |
| --- | --- | --- | --- |
| **Ansible** | Procedural | Push | Agentless |
| **Puppet** | Declarative | Pull | Agent-based |
| **Chef** | Procedural | Pull | Agent-based |
| **Terraform** | Declarative | Push | Agentless |

- **Procedural** specifies ordered steps. **Declarative** specifies the desired end state.
- With **push**, the management system initiates changes. With **pull**, an agent retrieves its configuration.

> **Memory aid:** In the typical setups covered here, Ansible and Terraform push without agents. Puppet and Chef use agents that pull.

### Languages and communication

| Tool | Written in | Configuration | Communication |
| --- | --- | --- | --- |
| **Ansible** | Python | YAML | SSH · TCP 22 |
| **Puppet** | Ruby | Puppet DSL | HTTPS · TCP 8140 |
| **Chef** | Ruby | Ruby-based DSL | HTTPS · TCP 443 (API) |
| **Terraform** | Go | HCL | Provider APIs · port varies |

> **Memory aid:** **Puppet and Chef share Ruby.** Pair Ansible with **Python/YAML** and Terraform with **Go/HCL**.

The lecture also mentions **TCP 10002** for Chef. The table shows the usual HTTPS port for the Chef Infra Server API.

### Recognising each tool

| Tool | Key terminology |
| --- | --- |
| **Ansible** | Playbook, inventory, Jinja2 template |
| **Puppet** | Manifest, module, catalogue |
| **Chef** | Recipe, cookbook, run-list |
| **Terraform** | Provider, resource, state file, plan |

### Mutable vs immutable infrastructure

| Mutable | Immutable |
| --- | --- |
| Update Nginx on the running VM. | Deploy a replacement VM with the new Nginx version. |
| Common with Ansible, Puppet and Chef. | Common with Terraform. |

Terraform can also update resources in place. Check the **plan** to see whether a resource will be updated or replaced.
