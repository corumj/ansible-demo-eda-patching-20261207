# Event Driven multi-distribution Linux Patching 
This repo exists to provide the setup and AAP project needed to demonstrate updating multiple Linux distributions using a workflow when notified about vulnerabilities.  

## 10,000 foot view 
```mermaid
graph TD;
    A("Capture preupgrade baseline")
    B("List packages to upgrade")
    C{"Await Approval"}
    D("Upgrade systems")
    E("Validate OS")
    F("Validate Application")
    G("Update ServiceNow Ticket")
    A --> B --> C --> D --> E & F -->G
```
## Demo Story
Scenario: A vulnerability is detected on a Debian VM running on OpenShift Virtualization. Automatically initiate a controlled remediation workflow, patch the VM, and validate application health.
- Part 1: Detect & Initiate Remediation
    - A vulnerability scanner identifies a vulnerable package on the Debian VM.
    - Event-Driven Ansible receives the vulnerability event.
    - ⭐ EDA automatically triggers an AAP remediation workflow targeting the affected VM.
        - Value: Reduced manual investigation and time to initiate remediation.


- Part 2: Orchestrate Patching with AAP
    - AAP identifies the required security update and performs readiness checks.
    - ⭐ AAP requests approval before executing the patching workflow.
        - Value: Reduced coordination overhead and operational risk.
        - Potential: Demonstrate different approval policies for production and non-production VMs.
    - AAP installs the required security update.
    - AAP reboots the VM if necessary and verifies connectivity.

- Part 3: Validate & Report Remediation
    - AAP verifies the updated package version and application health.
    - ⭐ AAP automatically records remediation results and updates the associated ticket or reporting system.
        - Value: Reduced manual validation and administrative effort.
        - Potential: Trigger a vulnerability rescan to confirm resolution.

## Playbooks

| Playbook | Workflow step | Purpose |
|---|---|---|
| `playbooks/pre-upgrade-baseline.yml` | Before patching | Records running services and listening ports on each host |
| `playbooks/updates.yml` | Patch | Applies updates with dnf/apt |
| `playbooks/post-upgrade-validate.yml` | After patching and reboot | OS health checks on all hosts, then Apache checks on `webservers` |
| `playbooks/validate-apache.yml` | Optional | Apache checks only |

Validation logic is in two roles:

- [`os_health_check`](playbooks/roles/os_health_check/README.md) covers the OS: reboot and kernel state, failed units, package DB, config drift, logs, disk, and regressions against the baseline. It doesn't depend on the application.
- [`validate_apache`](playbooks/roles/validate_apache/README.md) covers the app: service, config syntax, port, and HTTP from the host and from the controller.

Both roles publish their results with `set_stats` (`os_health_check_results`, `validate_apache_results`), so a later workflow node can write them to the ticket.

## Requirements 
    - Ansible Automation Platform 2.6+ 
    - Debian VM 