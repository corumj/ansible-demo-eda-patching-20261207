# Event Driven multi-distribution Linux Patching 
This repo exists to provide the setup and AAP project needed to demonstrate updating multiple Linux distributions using a workflow when notified about vulnerabilities.  

## 10,000 foot view 
```mermaid
graph LR;
    H("Resolve target host")
    A("Capture preupgrade baseline")
    B("List packages to upgrade")
    C{"Await Approval"}
    T("Mark ServiceNow ticket in progress")
    D("Upgrade systems")
    R{"Reboot if needed<br/>(survey: reboot_allowed)"}
    E("Validate OS")
    F("Validate Application")
    G("Close ServiceNow ticket with report")
    H --> A --> B --> C --> T --> D --> R --> E & F
    E & F -- always --> G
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
| `playbooks/reboot-if-needed.yml` | After patching | Reboots hosts that need it, only when the survey allows it |
| `playbooks/snow-ticket-in-progress.yml` | After approval | Sets the triggering incident to in progress with a work note |
| `playbooks/post-upgrade-validate.yml` | After patching and reboot | OS health checks on all hosts, then Apache checks on `webservers` |
| `playbooks/snow-ticket-close.yml` | Last (linked with **Always**) | Resolves the incident with the patching report, or adds the report and keeps it open if validation failed |


The logic is in four roles:

- [`os_health_check`](playbooks/roles/os_health_check/README.md) covers the OS: reboot and kernel state, failed units, package DB, config drift, logs, disk, and regressions against the baseline. It doesn't depend on the application.
- [`validate_apache`](playbooks/roles/validate_apache/README.md) covers the app: service, config syntax, port, and HTTP from the host and from the controller.
- [`servicenow_ticket`](playbooks/roles/servicenow_ticket/README.md) updates the triggering incident. Its `in_progress` entry point runs after approval, and its `close` entry point resolves the incident with a report built from the other roles' results.
- [`reboot_if_needed`](playbooks/roles/reboot_if_needed/README.md) checks whether a host needs a reboot, using the package manager signal and a kernel comparison. It reboots only when allowed, then confirms the reboot cleared the requirement.

### Reboot survey

Add [`playbooks/files/surveys/patching-workflow-survey.yml`](playbooks/files/surveys/patching-workflow-survey.yml) as the survey on the **workflow** job template, not on a single job template. That way its answers reach every node:

| Variable | Used by | Effect |
|---|---|---|
| `reboot_allowed` (`yes`/`no`, default `no`) | `reboot-if-needed.yml` | Reboot hosts that need it, or leave them running and report the pending reboot |
| | `post-upgrade-validate.yml` | `yes`: a host that still needs a reboot fails validation. `no`: it's only a warning |
| `reboot_serial` (default `100%`) | `reboot-if-needed.yml` | How many hosts reboot at once, e.g. `1` or `25%` |

When EDA launches the workflow, nobody is there to answer the survey, so the defaults apply (no reboot). To allow reboots for EDA-triggered runs, pass `reboot_allowed: "yes"` in the rulebook's `run_workflow_template` `extra_vars`.

`updates.yml` and the OS, Apache and reboot roles publish their results with `set_stats` (`patch_results`, `os_health_check_results`, `validate_apache_results`, `reboot_results`). AAP passes these to later workflow nodes, and `snow-ticket-close.yml` turns them into the ticket report.

### EDA trigger

`rulebooks/snow-incident.yml` watches the `incident` table with `timestamp_field: sys_created_on` and `sysparm_query: state=1`. It fires only for newly created incidents that are still New. The workflow's own updates (in progress, resolved) never re-trigger it. Each matching incident launches the **EDA Triggered - OS upgrade workflow** workflow template (organization `Default`). The incident record is passed along as `ansible_eda.event`.

The workflow template must have **Prompt on launch** enabled for **Variables**. Otherwise AAP drops `ansible_eda` (it isn't a survey question), and the ServiceNow nodes can't tell which ticket to update.

#### Targeting one server from the incident

Set the incident's **Configuration item** to a server CI to patch only that server. The first workflow node (`snow-resolve-target.yml`) looks up the CI and publishes its name as `patch_target`, and every host play runs against `demo:&{{ patch_target }}`. CI names must match AAP inventory hostnames (`cmdb-update.yml` creates them that way). With no CI, the workflow patches the whole `demo` group. A CI that isn't a host in `demo` fails the node, nothing is patched, and the ticket gets the report.

This uses `set_stats` instead of the workflow **Limit**: EDA only has the CI's sys_id, not a hostname, and a workflow limit reaches only job templates that prompt for it.

## Requirements 
    - Ansible Automation Platform 2.6+ 
    - Debian VM 