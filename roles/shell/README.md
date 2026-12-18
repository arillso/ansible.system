# Ansible Role: shell

Configures shell environment, MOTD (Message of the Day), and SSH banners for system login customization.

## Features

- **MOTD Configuration**: Customizable message of the day
- **Multiple Styles**: Standard, figlet, and minimal MOTD styles
- **SSH Banners**: Pre-authentication security banners
- **System Information**: Display system stats on login
- **Company Branding**: Customizable branding and environment labels

## Documentation

For detailed documentation including all variables, examples, and usage instructions, see:

**[https://guide.arillso.io/collections/arillso/system/shell_role.html](https://guide.arillso.io/collections/arillso/system/shell_role.html)**

## Quick Start

```yaml
- hosts: servers
  roles:
      - role: arillso.system.shell
        vars:
            shell_company_name: "My Company"
            shell_motd_style: "figlet"
```

## Variables

| Variable                   | Default                        | Description                                  |
| -------------------------- | ------------------------------ | -------------------------------------------- |
| `shell_motd_enabled`       | `true`                         | Manage the MOTD                              |
| `shell_motd_style`         | `"standard"`                   | MOTD style (`standard`, `figlet`, `minimal`) |
| `shell_ssh_banner_enabled` | `true`                         | Deploy a pre-auth SSH banner                 |
| `shell_company_name`       | `"Hetzner Cloud K3s Platform"` | Branding name shown in MOTD/banner           |
| `shell_environment`        | `"production"`                 | Environment label                            |
| `shell_node_type`          | `"generic"`                    | Free-form node type label in the MOTD footer |
| `shell_configure_aliases`  | `true`                         | Configure shell aliases                      |
| `shell_facts_dependency`   | `true`                         | Require the `facts` role                     |

See [`defaults/main.yml`](defaults/main.yml) for the complete list and [the guide](https://guide.arillso.io/collections/arillso/system/shell_role.html) for detailed docs.

## Check Mode

This role supports `--check` mode. The read-only command tasks (the `sshd -t` check on hosts that use the banner drop-in, and the bash completion hook check) run with `check_mode: false` and `changed_when: false`, so `sshd -t` also runs in check mode.

For that check, the role also creates the sshd privilege separation directory (`/run/sshd` on the Debian family) in check mode when it is missing, as sshd does on start. The shell task that restores the bash completion hook is skipped in check mode; all other tasks use modules that support check mode.

## License

MIT

## Author Information

This role was created by [arillso](https://github.com/arillso).
