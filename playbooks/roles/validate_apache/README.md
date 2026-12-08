# validate_apache

Validates Apache httpd after an OS upgrade on RHEL (`httpd`) and Debian
(`apache2`). It is the app-specific half of the post-upgrade checks; pair it
with `os_health_check`. To support another application, copy this role and
replace the checks with the ones for that application.

## Checks

| Check | Fatal by default |
|---|---|
| Service installed, running and enabled at boot | yes |
| `apachectl configtest` / `apache2ctl configtest` passes | yes |
| Required modules loaded (`validate_apache_required_modules`) | yes |
| Port `validate_apache_port` is listening | yes |
| HTTP request from the host itself returns an expected status (and content) | yes |
| HTTP request from the controller/EE succeeds, catching firewall or SELinux blocks | yes |
| No error-level entries in the last N lines of the error log | no |

## Key variables

| Variable | Default | Purpose |
|---|---|---|
| `validate_apache_port` | `80` | Port to check |
| `validate_apache_scheme` | `http` | `http` or `https` |
| `validate_apache_path` | `/` | URL path |
| `validate_apache_expected_status` | `[200]` | Acceptable status codes |
| `validate_apache_expected_content` | `""` | Text that must appear in the response. Set it to something your app serves |
| `validate_apache_remote_check` | `true` | Also request the URL from the controller |
| `validate_apache_required_modules` | `[]` | For example `[ssl, rewrite]` |

See `meta/argument_specs.yml` for everything else.

## Outputs

- A summary `debug` with `status`, `failures` and `warnings` for each host.
- `set_stats` publishes `validate_apache_results.<host>.{passed,failures,warnings}`.

## Example

```yaml
- name: Validate Apache
  hosts: webservers
  become: true
  gather_facts: false
  roles:
    - role: validate_apache
      validate_apache_expected_content: "Welcome to the demo app"
```

## Notes

- Read-only and idempotent. Safe to run in check mode.
- The remote check runs on `localhost` (the EE in AAP) without `become`.
