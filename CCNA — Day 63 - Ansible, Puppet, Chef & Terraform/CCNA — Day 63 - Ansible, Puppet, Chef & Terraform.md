# Configuration Management and Terraform

Configuration management tools automate repeatable configuration tasks across many devices. Instead of making the same CLI changes on each device, describe the desired changes centrally.

## 1. Ansible, Puppet and Chef

| | Ansible | Puppet | Chef |
| --- | --- | --- | --- |
| Written in | Python | Ruby-based | Ruby-based |
| Model | Push | Pull | Pull |
| Agent | Agentless | Agent-based | Agent-based |
| Configuration | YAML playbooks | Manifests (Puppet DSL) | Recipes/run-list (Ruby DSL) |
| Main connection | SSH TCP 22 | TCP 8140 | HTTPS (typically TCP 443 on modern Chef Infra) |

A **push** model initiates changes from the controller. A **pull** model has clients periodically request configuration from a server.

The course lists TCP 10002 for Chef; that is a legacy/platform-specific detail rather than the standard modern Chef Infra client API port.

### Ansible

| Component | Purpose |
| --- | --- |
| Inventory | Devices/groups to manage |
| Playbook | YAML file defining plays/tasks |
| Module | Implements a specific operation |
| Template | Generates configuration from variables (Jinja2) |

Ansible typically connects to Cisco IOS devices using SSH. The network device does not need an Ansible agent.

Example playbook using Cisco IOS modules (collection and inventory required):

```yaml
---
- name: Set switch configuration
  hosts: switches
  gather_facts: false
  connection: ansible.netcommon.network_cli
  tasks:
    - name: Configure VLAN
      cisco.ios.ios_vlans:
        config:
          - vlan_id: 10
            name: Engineering
        state: merged
```

### Puppet and Chef

Puppet agents request a configuration catalog from the Puppet server, then apply the desired state. Manifests describe resources and their desired configuration.

Chef clients retrieve policies/cookbooks from the Chef server. A **recipe** defines resources and actions; a **cookbook** packages related recipes and supporting files. A **run-list** specifies the recipes to apply and their order.

Many network devices cannot directly run these agents; an external system or platform-specific integration can manage them.

## 2. Declarative vs procedural

| Approach | Meaning |
| --- | --- |
| Declarative | Describe the desired end state |
| Procedural/imperative | Specify the steps or sequence to perform |

Puppet is declarative. Chef recipes are typically procedural in structure; Ansible tasks are ordered but modules can express declarative state.

**Idempotence:** applying the same desired configuration repeatedly should not cause unnecessary additional changes.

## 3. Provisioning vs configuration management

| Provisioning | Configuration management |
| --- | --- |
| Creates infrastructure resources | Configures and maintains resources |
| Example: create VMs/networks | Example: configure VLANs and install software |

**Infrastructure as Code (IaC)** describes infrastructure through version-controlled configuration files.

| Infrastructure model | Behavior |
| --- | --- |
| Mutable | Update existing deployed resources |
| Immutable | Replace resources with a new version instead of modifying them |

Configuration management often uses a mutable approach; provisioning tools can support immutable deployments. Neither approach is exclusive to a particular tool.

## 4. Terraform

Terraform is an agentless IaC provisioning tool written in Go. It generally uses a push model, calling provider APIs to create, modify or destroy infrastructure.

| Component | Purpose |
| --- | --- |
| HCL (HashiCorp Configuration Language) | Declarative infrastructure definitions; JSON also supported |
| Providers | Plugins that interact with platforms/APIs |
| Resources | Infrastructure objects to manage |
| State | Tracks real resources associated with configuration |

| Command | Purpose |
| --- | --- |
| `terraform init` | Initialize project/download providers |
| `terraform plan` | Preview proposed changes |
| `terraform apply` | Apply the plan |
| `terraform destroy` | Remove managed resources |

Terraform can update resources in place or replace them depending on the change and provider. State may contain sensitive information and must be protected.

Terraform primarily provisions infrastructure; Ansible is commonly used to configure it afterward.
