# reboot_if_needed

Reboots a RHEL or Debian host after patching, but only if the host needs a
reboot and `reboot_if_needed_allowed` is true. Otherwise it leaves the host
running and reports that a reboot is pending.

## How "needs a reboot" is detected

Either signal counts:

| Signal | RHEL | Debian |
|---|---|---|
| Package manager says so | `dnf needs-restarting -r` (dnf-plugins-core) | `/run/reboot-required` exists |
| Kernel is older than the newest installed kernel | `uname -r` vs `/boot/vmlinuz-*` | same |

The kernel comparison matters on Debian, where `/run/reboot-required` isn't created for every package.

## Behavior

| Reboot needed? | Allowed? | Result |
|---|---|---|
| no | any | Nothing happens |
| yes | yes | Reboots, waits for boot to finish, then checks again. Fails if a reboot is still needed (e.g. the boot loader default isn't the newest kernel) |
| yes | no | Host left running. The pending reboot is reported. Fails only if `reboot_if_needed_fail_when_pending: true` |

## Variables

| Variable | Default | Purpose |
|---|---|---|
| `reboot_if_needed_allowed` | `false` | Whether the host may be rebooted |
| `reboot_if_needed_fail_when_pending` | `false` | Fail when a reboot is needed but not allowed |
| `reboot_if_needed_timeout` | `900` | Seconds to wait for the host to return |
| `reboot_if_needed_post_reboot_delay` | `10` | Seconds to wait after it returns |
| `reboot_if_needed_verify` | `true` | Fail if a reboot is still needed after rebooting |
| `reboot_if_needed_msg` | see defaults | Message broadcast to logged-in users |

## Outputs

`set_stats` publishes `reboot_results.<host>` with `required`, `allowed`,
`rebooted`, `pending`, `reasons`, `kernel_before` and `kernel_after`, so a
later workflow node can record them (for example in the ServiceNow ticket).

## Example

```yaml
- name: Reboot hosts that need it
  hosts: all
  become: true
  gather_facts: false
  serial: 1
  roles:
    - role: reboot_if_needed
      reboot_if_needed_allowed: "{{ reboot_allowed | default(false) | bool }}"
```

## Notes

- Needs only `ansible.builtin`. Installed kernels are version-sorted on the host with GNU `sort -V`.
- Detection is read-only. In check mode the role reports what it would do and doesn't reboot.
- The reboot waits for `systemctl is-system-running --wait`. A host that boots
  "degraded" still counts as back up, and `os_health_check` reports the failed units.
