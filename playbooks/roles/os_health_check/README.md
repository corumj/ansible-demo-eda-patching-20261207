# os_health_check

Records a pre-upgrade baseline and runs post-upgrade OS health checks on RHEL
(8/9/10) and Debian (bookworm/trixie). It checks the OS only, so it works the
same no matter what application runs on the host.

## Modes

| `os_health_check_mode` | What it does |
|---|---|
| `capture` | Writes running services, listening TCP ports and failed systemd units to `os_health_check_baseline_file` on the host |
| `verify` (default) | Runs every check below, compares against the baseline, reports, then fails the host if any fatal check failed |

## Checks (verify mode)

| Check | RHEL | Debian | Fatal by default |
|---|---|---|---|
| Reboot pending | `dnf needs-restarting -r` | `/run/reboot-required` | yes |
| Running kernel is newest installed | `/boot/vmlinuz-*` vs `uname -r` | same | yes |
| Failed systemd units | `systemctl list-units --state=failed` | same | yes, for units not already failed in the baseline (those are warnings) |
| Services using replaced libraries | `dnf needs-restarting -s` | `needrestart -b` (warning if not installed) | no |
| Package database consistency | `dnf check` | `dpkg --audit`, `apt-get check` | yes |
| Unmerged package config files | `*.rpmnew`, `*.rpmsave` | `*.dpkg-dist`, `*.ucf-dist` | no |
| Error-level journal messages | `journalctl -p err -b` | same | no (warning only) |
| SELinux / AppArmor denials | `ausearch -m avc` | `journalctl -k --grep apparmor="DENIED"` | no |
| Free disk space | `/`, `/boot`, `/var` ≥ 10% | same | yes |
| Baseline regressions | boot-enabled services and ports gone since capture (idle on-demand services such as `rhsm.service` are warnings) | same | yes |

Each `*_fatal` variable turns a check into a warning (`false`) or a failure
(`true`). See `defaults/main.yml` and `meta/argument_specs.yml` for every option.

Every check runs before the role fails, so one run reports all problems.

## Outputs

- A summary `debug` with `status`, `failures` and `warnings` for each host.
- `set_stats` publishes `os_health_check_results.<host>.{passed,failures,warnings}`.
  Later AAP workflow nodes (for example the ServiceNow update) receive it as an extra var.

## Example

```yaml
- name: Capture baseline before patching
  hosts: all
  become: true
  gather_facts: false
  roles:
    - role: os_health_check
      os_health_check_mode: capture

- name: Verify after patching
  hosts: all
  become: true
  gather_facts: false
  roles:
    - role: os_health_check
      os_health_check_ignored_ports: [111]
```

## Notes

- The role always gathers fresh `min` and `hardware` facts. Cached facts
  (`fact_caching`) would otherwise report the pre-reboot kernel and old disk usage.
- Needs only `ansible.builtin`. Installed kernels are version-sorted on the host with GNU `sort -V`.
- Idempotent. `verify` changes nothing on the host. `capture` overwrites only the
  baseline file. It works in check mode because the read-only commands run with
  `check_mode: false`.
- Rollback: delete `os_health_check_baseline_file`.
