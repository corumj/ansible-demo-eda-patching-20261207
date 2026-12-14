# servicenow_ticket

Updates the ServiceNow incident that triggered the patching workflow through
EDA. There are two entry points, one per workflow node.

| Entry point | Workflow node | What it does |
|---|---|---|
| `in_progress` | Right after approval | Sets the incident to `in_progress` and adds a work note with the AAP workflow job, who launched it, and the start time |
| `close` | Last node | Builds a plain-text report from earlier nodes' results. If every check passed, it resolves the incident with the report as close notes. Otherwise it adds the report as a work note and leaves the incident open |

## Which ticket

The `servicenow.itsm.records` EDA source puts the incident record in the event,
so the defaults read `ansible_eda.event.sys_id` and `ansible_eda.event.number`.
For manual runs, set `servicenow_ticket_sys_id` or `servicenow_ticket_number`.

## Credentials

The role passes no `instance` parameters. The `servicenow.itsm` modules read
`SN_HOST` and `SN_API_KEY`, which the custom ServiceNow credential
(`playbooks/files/credentials/`) injects. Attach that credential to both job
templates. The instance has basic auth disabled, so authentication uses a
ServiceNow REST API key; its API access policy must cover the Table API.

## When the incident is resolved

`close` resolves the incident only if all of these are true:

- OS health results (`os_health_check_results`) were received, and every host passed.
- Application results (`validate_apache_results`) were received, and every host passed.

Otherwise the report starts with "Why the ticket was not resolved" and the
incident stays in `servicenow_ticket_failed_state` (default `in_progress`).
Set it to `on_hold` to park the ticket with `servicenow_ticket_failed_hold_reason`,
and set `servicenow_ticket_failed_assigned_to` / `servicenow_ticket_failed_assignment_group`
to hand it to a person or team. `snow-ticket-close.yml` does both.

The report also includes, for each host, the number of packages that changed
(from `patch_results`, published by `updates.yml`; the full list is in the AAP
job output, not the ticket), the reboot
status from `reboot_results` (rebooted, pending, or not required), and every
failure and warning.

## Variables

| Variable | Default | Purpose |
|---|---|---|
| `servicenow_ticket_sys_id` / `servicenow_ticket_number` | from `ansible_eda.event` | Ticket to update |
| `servicenow_ticket_aap_url` | `""` | AAP base URL. When set, notes link to the workflow job output |
| `servicenow_ticket_assigned_to` / `servicenow_ticket_assignment_group` | `""` | Optional assignment when work starts. Use sys_ids. Empty leaves them unchanged |
| `servicenow_ticket_close_state` | `resolved` | State when everything passed |
| `servicenow_ticket_close_code` | `Resolved – Permanent Fix Applied` | Close code when resolving. Use the stored **value** from the Resolution code choice list (right-click > Show Choice List), not the label. ServiceNow ignores unknown values and the resolve fails |
| `servicenow_ticket_failed_state` | `in_progress` | State when validation failed (`in_progress` or `on_hold`) |
| `servicenow_ticket_failed_hold_reason` | `awaiting_change` | Hold reason when the failed state is `on_hold` |
| `servicenow_ticket_failed_assigned_to` / `servicenow_ticket_failed_assignment_group` | `""` | Optional reassignment when validation failed. Use sys_ids. Empty leaves them unchanged |
| `servicenow_ticket_os_results` / `_app_results` / `_reboot_results` / `_patch_results` | the `set_stats` vars | Override to feed results from elsewhere |

## Example

```yaml
- name: Close ServiceNow ticket
  hosts: localhost
  connection: local
  gather_facts: false
  tasks:
    - name: Update the ticket
      ansible.builtin.import_role:
        name: servicenow_ticket
        tasks_from: close
```

## Notes

- Results reach this role because AAP passes `set_stats` artifacts from parent
  workflow nodes to their children as extra vars. The close node must come after
  (be a descendant of) the reboot and validation nodes.
- Link the close node to the validation nodes with **Always** edges. Otherwise
  a failed validation skips it and the ticket is never updated.
- Each run adds a journal entry, so re-running adds another note.
- Supports check mode: the incident modules report the change without making it.
