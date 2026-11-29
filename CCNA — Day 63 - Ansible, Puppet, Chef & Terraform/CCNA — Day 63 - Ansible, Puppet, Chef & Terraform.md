# Day 63 — Ansible, Puppet, Chef & Terraform

## Provisioning and Configuration Management

**Provisioning** creates infrastructure such as networks, virtual machines and cloud services. **Configuration management** applies and maintains settings. **Configuration drift** occurs when deployed systems diverge from the intended state.

**Infrastructure as code (IaC)** stores infrastructure definitions in files that teams can version and review. **Mutable** changes update existing resources. **Immutable** changes replace resources with new versions. A procedural task describes steps; a declarative resource describes the desired state. Tools can support both approaches.

## Configuration Management Tools

| Tool | Typical model | Main files and terminology |
| --- | --- | --- |
| Ansible | Agentless push from a control node, commonly over SSH or through device APIs | YAML playbooks, inventory, variables and Jinja2 templates |
| Puppet | Agents typically pull compiled configuration from a server over HTTPS, commonly TCP 8140 | Manifests declare resources. Modules group manifests, templates and related files. |
| Chef | Chef Infra Client typically pulls policy and cookbooks over HTTPS | A resource declares a setting. Recipes group resources, cookbooks group recipes and run-lists establish order. |

An **Ansible inventory** identifies devices and groups. A **playbook** selects the hosts and tasks. Variables supply device-specific values, and templates render configuration from those values.

## Terraform

Terraform primarily provisions infrastructure. Configuration files use **HCL** and declare resources. **Providers** communicate with platform APIs. **Terraform Core** compares configuration and tracked resources, builds a dependency graph and coordinates changes. **State** records how declared resources map to deployed objects. State can contain sensitive values.

| Step | What happens |
| --- | --- |
| Write | Define resources and provider settings |
| `terraform init` | Initialise the working directory, backend and providers |
| `terraform plan -out=PLAN_FILE` | Preview and save the proposed changes |
| `terraform apply PLAN_FILE` | Apply the saved plan |

For example, Terraform can provision a network and VM, then Ansible can configure services inside that VM. Review the plan for replacements and deletions before applying it. Shared state requires controlled access and locking where supported.
