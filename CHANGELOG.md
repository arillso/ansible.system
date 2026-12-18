# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **collection** (breaking): requires ansible-core 2.20 or newer; 2.18 and
  2.19 are end of life. `requires_ansible`, `requirements.txt` and
  `min_ansible_version` of all 15 roles move to 2.20.
- **collection** (breaking): requires Python 3.12 or newer on the controller
  and Python 3.9 or newer on managed hosts, the lowest versions ansible-core
  2.20 supports. ruff and black target `py312`, modules `py39`. The
  development and test tooling in `requirements.txt` needs Python 3.13.
- **docs**: every role entry point carries an `examples` block in
  `meta/argument_specs.yml`, so the role pages in the guide show a usage
  example.
- **facts**: the role description no longer uses "Enterprise-grade" or claims
  MOTD generation, which the `shell` role provides.
- **facts**: the Galaxy tags no longer list `motd`, `banner`, and `ssh`, which
  the role does not cover.
- **docs**: `meta/argument_specs.yml` no longer documents defaults the roles do
  not apply. `firewall_tables`, `tuning_sysctl_config`,
  `tuning_security_limits`, `tuning_packages_list`, `facts_role_name`,
  `facts_collection_name` and `facts_version` describe their computed or large
  default in the description instead; `tuning_network_sysctl_config` shows the
  actual default. A unit test fails when a spec default and
  `defaults/main.yml` drift apart.

### Fixed

- **shell**: the `sshd -t` check runs on every run that places the Banner in
  a drop-in, not only when the drop-in changed. It no longer depends on
  `when: ... is changed`, which ansible-lint reported as `no-handler` in
  playbooks that lint the installed collection, and a drop-in left by an
  aborted run is still checked on the next one.
- **shell**: before the `sshd -t` checks (drop-in check and `sshd_config`
  validation), the role creates `/run/sshd` on the Debian family when it is
  missing. `sshd -t` failed with "Missing privilege separation directory" on
  hosts where sshd is stopped or socket activated.
- **access**: before the `sshd -t` validation of `sshd_config`, the role
  creates `/run/sshd` on the Debian family when it is missing. The validation
  failed with "Missing privilege separation directory" on hosts where sshd is
  stopped or socket activated.
- **packages**: `apt_config.yml`, `keys.yml` and `repositories.yml` set the
  APT change flags from the registered results without
  `when: ... is changed`, which ansible-lint reported as `no-handler`.
  `no-handler` is no longer skipped in `.ansible-lint`.

## [3.0.0] - 2026-11-21

### Added

- **zram**: `zram_kernel_module_meta_package` (opt-in, empty by default)
  installs a kernel flavour metapackage, so a kernel upgrade does not leave zram
  without its module. `linux-modules-extra-<kernel>` alone only covers the
  running kernel.
- **zram**: `zram_restart_on_change` restarts `zramswap` on a config change even
  while zram swap holds data.
- **firewall**: `firewall_ssh_port` sets the SSH port of the default input
  chain and follows `access_ssh_port` when that is set.
- **firewall**: tables take named `sets` (`name`, `type`, `flags`,
  `elements`), referenced as `@name` in rules.
- **firewall**: a chain without `hook` is a regular chain for `jump`/`goto`.
- **firewall**: `replace: true` on a table drops what earlier levels defined
  for it; `order` on a rule sorts it within its chain after merging (the
  default log-and-drop rule uses `1000`).
- **firewall**: `reject_with` accepts `icmpv6-*`, `icmpx-*` and `tcp-reset`.
- **python**: `python_pip_break_system_packages` (default `false`) passes
  `break_system_packages` to the pip module, so system-wide installs and
  `python_upgrade_pip` work on PEP 668 distros (Debian 12+, Ubuntu 23.04+).

### Changed

- **zram**: `zram_enabled: false` now disables an existing `zramswap.service`
  instead of leaving it enabled. zram stays active until the next reboot; the
  role does not stop it, because swapoff can fail when RAM is short.
- **zram**: a changed `/etc/default/zramswap` restarts `zramswap` only while the
  zram swap is empty; otherwise the change waits for the next reboot and the
  role reports it on every run until then.
- **systemd**: unit file changes trigger an immediate `daemon-reload` at the end
  of `unit.yml` instead of a handler, so services managed in the same run start
  with the new definition. The reload also runs when a later unit fails. The
  `systemd: daemon-reload` handler stays for playbooks that notify it.
- **systemd**: `systemd_validate_units` now runs `systemd-analyze verify` on each
  service, mount, swap, target and slice unit before it is written
  (`--man=no`); drop-ins, templates and triggering units (timer, socket, path,
  automount) are not verified. A missing `ExecStart` binary now fails the deploy: install it
  first or set `systemd_validate_units: false`.
- **systemd**: `systemd_backup_units` defaults to `false`, because backups pile
  up in the unit directories.
- **systemd**: a unit with `state: absent` is stopped and disabled before its
  file is removed, unless a vendor unit of the same name exists in
  `/usr/lib/systemd/system`; template units (`foo@.service`) are only removed.
- **access**: `access_ssh_subsystem_sftp` defaults to `internal-sftp` instead of
  the Debian-only `/usr/lib/openssh/sftp-server`, so sftp works on EL 8/9.
- **access**: `sshd_config` now sets `UsePAM yes` (`access_ssh_use_pam`) and
  includes `/etc/ssh/sshd_config.d/*.conf` (`access_ssh_include_dir`, empty
  string disables) when that directory exists, which skips EL 8 (OpenSSH < 8.2).
  The Include follows the role's settings and the `access_ssh_config_extra`
  options before any `Match` key, so those single-value settings keep
  precedence over drop-ins; list options such as `AllowUsers` add up.
- **access**: the argument spec entry point `ssh` is renamed to `ssh_server` to
  match `tasks/ssh_server.yml`.
- **ansible**: `/root/.ssh/config` is now managed as a marked block instead of
  being overwritten, and the hosts come from the new `ansible_ssh_git_hosts`
  (default `github.com`, `gitlab.com`). The unmarked stanza written by earlier
  versions is removed.
- **ansible**: with `ansible_otel_enabled: true` the role sets
  `ANSIBLE_CALLBACKS_ENABLED`, which replaces `callbacks_enabled` from the
  repo's `ansible.cfg`; keep others via `ansible_otel_extra_callbacks`.
  OpenTelemetry now requires `ansible_install_method: pipx`.
- **firewall** (breaking): `firewall_global`, `firewall_group` and
  `firewall_host` are merged instead of replacing the level before. Tables
  match on family and name, chains and sets on name; later levels override
  chain settings and sets and append rules. Configs that repeated the base
  rules now get them twice; set `replace: true` on the table for the old
  behaviour.
- **firewall** (breaking): a chain without `hook` no longer defaults to the
  input hook; setting `type`, `priority` or `policy` without `hook` fails.
- **firewall** (breaking): every config change deletes and recreates the
  managed tables. Runtime state in them (set elements added by fail2ban or
  crowdsec, rules inserted by other tools, counters) is lost; keep such tools
  in their own tables.
- **firewall**: config changes reload nftables (`firewall: reload`) instead of
  restarting it, so the host is never left without rules between stop and
  start.
- **firewall**: the config deletes and recreates its tables instead of
  flushing them, and stopping the service deletes them, so a stopped firewall
  no longer leaves empty `policy drop` chains behind.

- **facts**: `last_run.json` is written by a role task instead of the
  `last.fact` script, so it records the last deployment instead of the last
  fact gather. The role removes `/etc/ansible/facts.d/last.fact`.
- **facts**: container detection now actually runs (see Fixed), which adds the
  runtime version and health probes to every fact gather on container hosts.
- **facts**: `system.fact` no longer reports `security_updates_available`;
  `security.fact` is the only source.
- **network** (breaking): `network_resolved_llmnr` and
  `network_resolved_multicast_dns` default to `no`, so hosts stop resolving
  `.local` and bare peer names over mDNS/LLMNR. Set both to `true` to keep the
  old behaviour.
- **network** (breaking): the argument spec entry point `dns` is renamed
  to `resolv` to match `tasks/resolv.yml`; use `tasks_from: resolv`.
- **network**: the `network_resolved_*` options for `[Resolve]` take a bool,
  rendered as `yes`/`no`, or a string for systemd's extra values such as
  `resolve` or `allow-downgrade`. Unquoted `no` in YAML used to render as
  `False`.
- **network**: systemd-resolved is restarted inside the tasks, before
  `/etc/resolv.conf` is relinked, instead of in a handler at the end of the
  play. `network_restart_services` also gates the NetworkManager reload.
- **network**: with systemd-resolved and NetworkManager installed, the role
  sets `dns=systemd-resolved` in
  `/etc/NetworkManager/conf.d/90-arillso-dns-resolved.conf`; opt out with
  `network_resolved_manage_networkmanager: false`.

- **ready**: the role waits with `wait_for_connection` and
  `cloud-init status --wait` instead of `wait_for` on port 22 and polling
  `status.json`. It uses the inventory's connection settings (`ansible_host`,
  `ansible_port`, ProxyJump) and no longer needs `community.general`.
- **python**: the `pip` and `requirements` entry points share one pip task
  (`tasks/install.yml`). `python_upgrade_pip` now retries like the other
  install tasks.
- **python**: `python_virtualenv_python` defaults to `""` instead of `python3`;
  the pip module then chooses the interpreter. A value set together with the
  venv module now fails with the module's error instead of being dropped.
- **bitwarden_secrets**: `bitwarden_secrets_version` defaults to `2.1.0`
  instead of `1.0.0` (new major release of the `bws` CLI).
- **packages**: `packages_apt_get_assume_yes` and `packages_apt_fix_broken`
  default to `false`. Both wrote host-wide APT settings, so manual
  `apt-get remove` ran without confirmation. The role's own apt calls do not
  need them.
- **packages**: a package without `install_recommends` follows
  `packages_apt_install_recommends` instead of always forcing `yes`.
- **packages**: a failed cache update fails the play, including `NO_PUBKEY`
  errors that were only printed as a warning before.
- **packages**: `packages_apt_conf` values are written in double quotes, as
  apt.conf requires; block values (`{ … }`) and already quoted values stay as
  given, and a value with a stray `"` fails with a clear message.
- **logging**: `logging_rsyslog_modules` defaults to `[imuxsock, imjournal]` on
  EL, and `logging_logrotate_su` defaults to `root adm` on Ubuntu.
- **logging**: on EL, rsyslog creates log files as `root` with mode `0600`
  (`logging_rsyslog_file_group`, `logging_rsyslog_file_create_mode`), as the
  distro does, so `/var/log/secure` is no longer readable by `adm`.

- **thermal**: the role now skips hosts without an Intel x86_64 CPU and prints
  why; thermald and `coretemp` do not support them.
- **thermal**: temperature thresholds are validated: 20000-120000 millidegrees,
  passive below active.
- **tuning**: `tuning_grub_cmdline_linux_append` defaults to
  `transparent_hugepage={{ tuning_transparent_hugepages }}` instead of
  `transparent_hugepage=never`, so GRUB and `disable-thp.service` agree. A
  parameter whose key is already in `GRUB_CMDLINE_LINUX` once is replaced in
  place instead of appended next to the old value; repeatable keys such as
  `console=` are only appended. An empty string leaves GRUB untouched.
- **tuning**: `tuning_packages_list` is a list of package names, as its
  argument spec always said. Lists of dicts are no longer accepted.
- **tuning**: `tuning_cpu_governor`, `tuning_io_scheduler` and
  `tuning_io_scheduler_override` now take effect (any value other than `auto`
  is used as is), and `tuning_io_scheduler_devices` takes device names that
  replace the detected disks. A governor the driver does not offer fails
  early; `auto` picks `powersave` on pstate drivers and `schedutil` or
  `ondemand` otherwise, instead of choosing by CPU vendor.
- **tuning**: `vm.swappiness` comes only from `tuning_swap_swappiness`, which
  wins over the same key in `tuning_sysctl_config`. Before, both wrote the
  file and the role was never idempotent.
- **tuning**: `net.ipv4.tcp_congestion_control` is optional by default
  (`tuning_optional_sysctl_params`), and `tcp_bbr` is loaded and persisted.
  Optional sysctls the kernel does not offer are skipped and removed from the
  drop-in instead of failing.
- **tuning**: an I/O scheduler that a device does not offer now warns instead
  of failing the role.

### Removed

- **firewall**: the unused handlers `firewall: reload systemd`,
  `firewall: start`, `firewall: stop` and `firewall: restart`, and the unused
  `/etc/nftables` directory.

- **logging**: the unused handler `logging: reload rsyslog` and the unused
  internal variable `_logging_logrotate_default_options`.
- **shell**: the `system-status-precompute` cron job and `motd-utils.sh`, whose
  output nothing read, plus the variables `shell_enable_background_processing`,
  `shell_status_precompute_interval`, `shell_status_cache_ttl`,
  `shell_status_cache_dir`, `shell_motd_show_performance`,
  `shell_motd_show_network` and `shell_motd_show_cloud_info`. The role removes
  the old cron job and files from existing hosts.

- **systemd**: unused `systemd_debug_mode` variable.
- **access**: `access_sudoers_validate` was never read. Use
  `access_validate_sudoers`.
- **ansible**: unused `ansible_debug_mode`, internal arch vars and the
  `ansible: daemon-reload` handler.
- **bitwarden_secrets**: `armv7l` support (no upstream release asset exists),
  `bitwarden_secrets_state: latest` (it was accepted but never installed
  anything) and the unused `bitwarden_secrets_debug_mode`.
- **ready**: `ready_ssh_port`, `ready_check_retries`, `ready_check_delay` and
  `ready_rescue_pause`. Use `ready_cloud_init_timeout` for the cloud-init wait.
- **network** (breaking): the handlers `network: restart networkd` and
  `network: restart resolved` are removed; drop `notify` entries for them
  outside the role. `network_netplan_renderer`, `network_debug_mode`,
  `network_systemd_networkd_restart` and `_network_common_dns_servers` were
  never used.

- **facts**: the handlers `facts: refresh`, `facts: restart ssh` and
  `facts: update motd` and the variable `facts_ssh_service_names`. No task
  notified them.
- **facts**: variables that were never read and have no sensible
  implementation: `facts_security_check_method`, `facts_logging_level`,
  `facts_concurrent_execution` and `facts_cache_compression_enabled`.
- **python**: `python_virtualenv_enabled` was never read.
- **python**: unused `_python_common_packages` and `vars/main.yml`.
- **packages**: `packages_gpg_keyservers` was never read. Keyserver imports use
  the `keyserver` of each `packages_keys` entry.

- **thermal**: `fancontrol` is no longer installed or stopped; the role never
  configured it. Add it to `thermal_packages` if needed.
- **thermal**: the unused `thermal: restart cpufrequtils` handler.
- **tuning**: `net.ipv4.tcp_fack` (removed in kernel 4.15) from
  `tuning_network_sysctl_config`; the role also removes it from the drop-in.
- **tuning**: the network offload task (it only re-enabled features that were
  already on), the never-notified handlers `Validate grub update` and
  `Validate service states`, and the unused `_tuning_*_mapping` and
  `_tuning_available_*` vars.

### Fixed

- **firewall**: `/etc/nftables.conf` is checked with `nft -c` before it is
  installed. A broken config used to be installed and fail to load.
- **firewall**: the default input chain accepts ICMPv6 neighbor discovery and
  router advertisements; dual-stack hosts lost IPv6 without them.
- **firewall**: the systemd override resets the distro's `ExecReload`. On EL it
  flushed the whole ruleset, including Docker and kube-proxy tables.
- **firewall**: tables removed from the YAML are deleted on the next run
  instead of staying in the kernel.
- **firewall**: `reject_with` rendered invalid nft syntax
  (`reject with icmp-admin-prohibited`).
- **firewall**: `log_prefix: ""` still rendered a log statement; it now
  switches logging off for the rule.
- **zram**: `linux-modules-extra-<kernel>` is installed only when `modinfo zram`
  fails, so built-in modules and custom kernels no longer break the run.
- **zram**: a fresh install no longer restarts `zramswap`; the config is written
  before `zram-tools` starts the service.
- **zram**: `--check` on a host without `zram-tools` no longer fails on the
  unknown `zramswap` unit.
- **zram**: the role asserts `zram_percent` (1..100) and `zram_priority`
  (0..32767) and fails when `systemd-zram-generator` or `zram-config` is
  installed.
- **zram**: the no-op `packages_update_cache` on the cache include is removed.

- **logging**: `rsyslog.conf` writes the EL log files (`/var/log/messages`,
  `secure`, `maillog`, `cron`) on EL instead of the Debian ones, and reads the
  journal there, so EL hosts no longer lose local logs. On Ubuntu it leaves
  the standard rules to `/etc/rsyslog.d/50-default.conf`, which wrote every
  message twice.
- **logging**: `logrotate.conf` no longer rotates `/var/log/wtmp` and `btmp`,
  which every supported distro already ships in `/etc/logrotate.d`; logrotate
  failed with `duplicate log entry`.
- **logging**: the rsyslog configuration failed `rsyslogd -N1` on Debian and
  Ubuntu: `$KLogPermitNonKernelFacility` is now the `imklog` module parameter,
  and `logging_rsyslog_work_directory` defaults to `/var/spool/rsyslog` outside
  EL, where `/var/lib/rsyslog` does not exist.
- **logging**: `logging_rsyslog_traditional_log_format` was inverted. The
  default (`false`) now writes high-precision timestamps; `true` writes the
  traditional format.
- **logging**: a `logging_rsyslog_remote_servers` entry without `protocol`
  failed to render; it now defaults to `udp` as documented.
- **logging**: `--tags logrotate`, `rsyslog` and `syslog` now run the tasks of
  the included files, not only the include.
- **logging**: an rsyslog entry whose `priority` changes no longer leaves its
  old `<priority>-<name>.conf` behind, and `state: absent` removes the file
  whatever its priority. Files left behind by a priority change are only
  removed if the role wrote them; files written by earlier versions carry no
  marker and are left alone.
- **logging**: `logrotate.conf` is validated before it is written
  (`logrotate -d`). A changed rsyslog configuration is checked with
  `rsyslogd -N1` before the restart handler runs; if it fails, the backups are
  restored and entries created in that run are removed.
- **logging**: plays with `gather_facts: false` work; the role gathers the
  minimal facts it needs for the distro defaults.
- **network**: with systemd-resolved, `network_dns_nameservers`,
  `network_dns_search` and `network_dns_domain` now fill `DNS=` and `Domains=`
  unless `network_resolved_dns` / `network_resolved_domains` are set.
- **network**: `systemd-resolved` is installed when it is missing, as on
  Debian 12, Ubuntu 24.04 and EL 9 where it is a separate package.
- **network**: `netplan generate` validates the new file before it is written,
  so an invalid config no longer stays in `/etc/netplan`.
- **network**: `/etc/resolv.conf` links to `/run/systemd/resolve/resolv.conf`
  when the stub listener is off, and every boolean spelling of
  `network_resolved_dnsstublistener` that systemd accepts is recognised.
- **network**: handlers set `become: true`.

- **shell**: the SSH banner is set via the drop-in
  `/etc/ssh/sshd_config.d/50-arillso-shell-banner.conf` when `sshd_config`
  includes that directory, so it no longer conflicts with the access role.
  Without an `Include` (EL 8) the `Banner` line goes before the first `Match`
  block instead of the end of the file.
- **shell**: `/etc/profile.d/bash_history.sh` and `custom_prompt.sh` only act in
  bash, so sh and zsh logins no longer print `shopt: not found`.
- **shell**: bash completion comes from the `bash-completion` package's own
  hook instead of a template that broke completion on EL and called `shopt` in
  sh and zsh logins. Hosts with the old hook (apt, dnf, yum) get the package
  hook restored.
- **shell**: `/etc/motd` shows a static banner on non-Debian hosts instead of
  being emptied.
- **shell**: `shell_ssh_banner_show_legal_notice: false` hides the legal notice.
- **shell**: company name, node type and environment are shell-quoted in the
  MOTD scripts.
- **shell**: `shell_motd_show_system_info` and `shell_motd_show_footer` now
  enable or remove `10-sysinfo` and `90-footer`.

- **systemd**: the journald restart handler escalates with `become`, honours
  `systemd_journald_restart_on_change` given as a string and no longer restarts
  journald a second time when `systemd_journald_service_state` is `restarted`,
  nor starts it when the state is `stopped`.
- **systemd**: unit items must set exactly one of `content` or `unit`, and
  structured sections must be mappings or empty; a `null` option value renders as a
  reset line (`ExecStart=`) instead of being dropped, also inside a list.
- **systemd**: local template and copy tasks no longer retry on failure.
- **access**: with `exclusive: true`, each key removed the keys written before
  it, so only the last key stayed in `authorized_keys`. All present keys of a
  user with an exclusive key, from `access_users[].ssh_keys` and
  `access_ssh_keys` together, are now written in one call. An exclusive key
  with `state: absent` no longer makes the user exclusive.
- **access**: the per-key `user` in `access_users[].ssh_keys` was ignored and
  the key went to the parent user. Keys for a user marked `state: absent` are
  skipped.
- **access**: `append` in `access_users` is now declared in the argument spec;
  `append: false` was rejected by validation.
- **access**: groups with `state: absent` are removed after users, so removing
  a user and its primary group in one run no longer fails.
- **access**: sudoers entries are checked before deployment. A name with `.` or
  `~` (silently ignored by sudo) or `/`, and an entry with neither or both of
  `user` and `group`, now fail with a clear message. Entries with
  `state: absent` may still use `.` and `~` to clean up such files.
- **access**: a sudoers entry without `commands` failed to render on
  ansible-core 2.19+; it defaults to `ALL` again.

- **ready**: a reboot during the cloud-init run made the host unreachable,
  which the `rescue` path never caught. The role now waits for the connection again and
  repeats the cloud-init check.
- **ready**: the role reported a host as ready while cloud-init was still
  running, between two stages or after `rescue`, and ignored cloud-init errors.
- **ready**: the role failed without `ansible_host` in the inventory and with
  `ansible_port`, ProxyJump or SSH servers other than OpenSSH.
- **ready**: hosts without cloud-init (bare metal, containers) spent about
  160 seconds in the failure path on every run; the cloud-init wait is now
  skipped there.
- **ready**: the README example used the undefined `ready_timeout` and lacked
  `gather_facts: false`; the check mode section was wrong.

- **shell**: the MOTD scripts parse every JSON value with `jq`, but the role
  relied on the `facts` role to install it. With `shell_facts_dependency: false`
  every value silently fell back to its default. The role now installs `jq`
  itself whenever `shell_motd_enabled` is set.
- **ansible**: `ansible_otel_enabled: true` failed on the undefined
  `ansible_otel_workload_type` (now defaults to `ansible`) and never enabled
  the `community.general.opentelemetry` callback.
- **ansible**: the service now clones or updates the checkout (fetch plus
  forced checkout) before the galaxy installs; a failed fetch keeps the
  existing checkout. Playbook mode never
  cloned the repo, and pull mode installed requirements from the previous
  revision.
- **ansible**: an empty `ansible_environment` rendered an omit placeholder as
  `Environment=`; values are now quoted, so spaces survive.
- **ansible**: the timer no longer `Requires=` the service, which started
  ansible-pull immediately on every timer start, bypassing the schedule and
  `RandomizedDelaySec`.
- **bitwarden_secrets**: unsupported architectures fail early instead of
  silently installing the x86_64 binary.
- **bitwarden_secrets**: the installed version is compared exactly, so
  `2.1.0` no longer matches an installed `12.1.0`.
- **bitwarden_secrets**: a custom `bitwarden_secrets_install_path` is created
  if missing; an existing directory keeps its mode.
- **bitwarden_secrets**: with `gather_facts: false` the role gathers the
  architecture fact itself, and `--tags install` or `--tags download` no
  longer fail on an undefined variable.
- **bitwarden_secrets**: `unzip` is only installed for `state: present`, so
  uninstalling works without package repositories.
- **bitwarden_secrets**: `--check` on a host without `bws` no longer fails at
  the extract step and makes no changes on the target.
- **bitwarden_secrets**: Renovate now reads the `bws-v*` upstream tags.
- **python**: `python_requirements_files` with `virtualenv` failed with
  `parameters are mutually exclusive: executable|virtualenv`, and with the
  default `python3 -m venv` because `virtualenv_python` was always passed.
- **python**: `virtualenv_python` was dropped for any `virtualenv_command`
  containing `venv`, e.g. `/opt/venvs/bin/virtualenv`.
- **python**: with `--tags pip` or `--tags requirements` no package was
  installed, because the included pip task carried no tags.
- **python**: the argument spec no longer declares a Debian-only default for
  `python_system_packages` (`python3-venv` does not exist on EL).
- **python**: an empty `python_pip_extra_args` is omitted instead of passed.
- **packages**: `packages_apt_conf` failed on every entry (the template read
  `item` instead of the loop variable). The defaults example now uses
  `settings:`, matching the argument spec.
- **packages**: `packages_unattended_upgrades_version_pins` failed to render
  and used `>>`, which APT pins do not support. Each pin now allows
  versions starting with the pinned value (with optional epoch, e.g. `15`
  matches `15+248`) and blocks every other version. An unquoted decimal such as
  `1.20` fails with a clear message.
- **packages**: a `packages_list` entry without `state` failed the install task.
- **packages**: `packages_unattended_upgrades_download_only: true` disabled the
  download and still installed upgrades. It now downloads only.
- **packages**: `packages_unattended_upgrades_install: false` removed the
  package before stopping its unit, which failed the play. The unit is stopped
  first, and only if it exists.
- **packages**: changes to the APT configuration, proxy, mirror or lists
  directory refresh the cache before packages are installed, not at the end of
  the play. The cache is no longer refreshed twice after repository or key
  changes.
- **packages**: `packages_upgrade: true` (or unquoted `yes`) was skipped
  silently; it now runs a safe upgrade.
- **packages**: `packages_apt_conf` was skipped when `packages_cache_enabled`
  was false and applied twice when the clean entry point ran.

- **thermal**: `sensors-detect` reports a change when it edits `/etc/modules`
  and fails when the binary is missing or the probe crashes.
- **thermal**: `--check` on a host without thermald no longer fails at the
  service step or the restart handler.
- **thermal**: the platform name is escaped in `thermal-conf.xml`, so names
  with `&`, `<` or `--` give valid XML.
- **tuning**: the swap file's filesystem is the longest matching mount point.
  With `/` and `/var` mounted, a swap file below `/var` read 0 MB free and
  failed; `/boot` also matched `/bootstrap`.
- **tuning**: the free-space check only runs when the swap file is created or
  resized, and check mode no longer fails on the swap verification.
- **tuning**: the CPU governor and THP are written with `tee`; `copy` cannot
  write to sysfs. The cpufreq service is enabled before the governor check.
- **tuning**: SUSE installs `cpupower` instead of the non-existent
  `kernel-tools`.
- **tuning**: the ring-buffer check compares against the current settings
  only, not the "Pre-set maximums" section.
- **tuning**: the I/O scheduler is set when it is available but not active;
  before, its name anywhere in the sysfs line skipped the write. A device
  without an elevator (bare `none`) counts as matching `none`.
- **tuning**: the tuned profile is compared by name; `balanced` no longer
  matches an active `balanced-battery`.
- **tuning**: the cpupower config no longer embeds a timestamp, which
  restarted `cpupower` on every run.
- **tuning**: the I/O scheduler report referenced an undefined `type` key.

- **facts**: boolean settings reached the fact scripts as `True`/`False` and
  never matched `true`. Container detection and the container cache were
  always off, and `facts_debug_enabled` had no effect.
  `facts_enable_container_detection` now gates all runtime probes.
- **facts**: `facts_enable_security_updates` and `facts_enable_static_cache`
  were read as shell variables and had no effect.
- **facts**: `facts_cache_enabled` was ignored by the cloud, security and system
  facts. With `false` the shell MOTD now runs `security.fact` and `cloud.fact`
  on every login, which adds their probe time to each SSH login.
- **facts**: `facts_debug_enabled` had no effect on `run.fact`.
- **shell**: the MOTD scripts read the facts cache from the hardcoded
  `/var/cache/ansible-facts` and ignored `facts_cache_dir`.
- **facts**: a timed-out container probe aborted `container.fact` without
  output.
- **facts**: `container.fact` reset the cache directory to `0755` on every
  gather, and wrote its cache file as `0644`. Both are now `0700`/`0600`.
- **facts**: the role created `/var/cache/ansible-facts` regardless of
  `facts_cache_dir`.
- **facts**: `facts_version` contained the whole `ansible-galaxy` output line
  instead of the version. It is read from `MANIFEST.json` or `galaxy.yml`.
- **facts**: a failed probe in `system.fact` and `security.fact` returned its
  partial output plus the default, e.g. `virtualization_type: "none\n…"` on
  bare metal.
- **facts**: `cloud.fact` cached failed metadata lookups for the full
  `facts_cache_ttl_cloud` and kept serving a cache written for another
  provider. Failed lookups now expire after `facts_cache_default_ttl`.
- **facts**: the local facts refresh had no tag and was skipped with
  `--tags facts`.
- **facts**: the README example used the nonexistent `facts_cache_ttl`.
- **facts**: settings that were documented but never read now work:
  `facts_cache_cleanup_enabled`/`facts_cache_cleanup_age_days` delete stale
  cache files (not `last_run.json`), `facts_script_execution_timeout` limits
  each fact script, `facts_error_on_failure` fails the role on a fact script
  without valid JSON, and `facts_system_collect_*` switch sections of
  `system.fact`. `storage` (root filesystem) and `performance` (load average,
  uptime) are new fields, collected on every run instead of from the 24-hour
  cache.
- **facts**: `facts_container_collect_*` now switch the inventory section,
  the health probes and new `volumes_count`/`networks_count` per docker/podman
  engine. `facts_network_collect_*` and `facts_cache_ttl_network` drive the new
  `network.fact` (interfaces, routes, DNS, firewall frontend).
- **shell**: the MOTD never showed the external IP: `10-sysinfo` read the
  nonexistent `.cloud_provider.generic.ipv4` from `system.json`. `cloud.fact`
  now reports `public_ipv4` from the metadata service and the MOTD reads it
  from `cloud.json`. `10-sysinfo` also aborted under `set -e` when
  `system.json` was missing.

### Security

- **bitwarden_secrets**: the archive was downloaded to the fixed path
  `/tmp/bws-<version>.zip` and an existing file there was reused, so any local
  user could plant a `bws` binary that the role then installed as root. The
  download now goes to a private temporary directory that is always removed.
- **bitwarden_secrets**: the archive is verified against the upstream
  `bws-sha256-checksums-<version>.txt`, and download, check and extraction all
  run as root. A mirrored `bitwarden_secrets_download_url` keeps working while
  the list is reachable; air-gapped hosts set `bitwarden_secrets_checksum` or
  skip the check with `bitwarden_secrets_checksum_url: ""`.
- **packages**: armored keys were staged as root at a fixed path
  `/tmp/<label>-armored.asc`, which a local user could replace with a symlink.
  They are now staged in a fresh temporary file that is always removed.

## [2.0.4] - 2026-11-04

### Fixed

- **shell**: the MOTD showed `Last Deployment : No recent deployments` as soon
  as the last run was older than 24 hours. The footer now reads
  `last_run.json` without an age limit; `system.json` and `cloud.json` keep
  the 24-hour limit.

## [2.0.3] - 2026-10-31

### Fixed

- **shell**: the MOTD printed two conflicting node types. The header line is
  dropped; the footer's `shell_node_type` is the only one shown.
- **shell**: memory below 1 GB rendered as `.8 GB` because `bc` drops the
  leading zero. The value is now formatted with `awk`.
- **shell**: the footer, including its error fallback, showed placeholder
  security and support contacts. `enterprise_security_contact` and
  `enterprise_support_contact` now render only when set, and their values are
  passed as quoted `printf` arguments.
- **facts**: the cloud fact reported provider `auto`. The provider is now
  resolved at template time from the gathered DMI facts, limited to
  `facts_cloud_providers_enabled`; containers stay `generic`. `vultr` is added
  to the default `facts_cloud_providers_enabled`, so Vultr hosts are detected
  without extra configuration. Hosts with a cache from 2.0.2 keep the old
  values until `facts_cache_ttl_cloud` expires.
- **facts**: GCP metadata requests now send `Metadata-Flavor: Google`, AWS
  requests use an IMDSv2 token, `curl` fails on HTTP errors, and
  `metadata_available` is `true` only when the instance ID was fetched.
- **facts**: `facts_enable_cloud_metadata: false` had no effect because the
  script read a shell variable of that name. The Ansible variable is now
  templated into the script.
- **ci**: the nightly CodeQL job installed `requirements.txt` on Python 3.12,
  the default of `security-code.yml`, and failed once `sphinx>=9.2.0` (requires
  Python 3.13 or newer) landed. `nightly-security.yml` now pins
  `python-version: "3.13"`, matching `pull-request.yml` and `merge.yml`.

### Changed

- **ci**: reusable workflow refs and the Renovate preset pin now point at the
  `2026-10-31` tag of `arillso/.github`.
- **deps**: Python development dependencies, molecule image digests and the
  pinned `.python-version` (3.15.1) were updated by Renovate.

## [2.0.2] - 2026-09-04

### Fixed

- **packages**: `_packages_keys_normalised` is a `set_fact`, so it survived
  between `tasks_from: keys` includes. A second consuming role re-processed the
  first role's entry and wrote one vendor's key into the other's keyring, which
  broke `apt update`. The normalised list is now reset at the start of
  `_keys_normalise.yml`, and each entry carries its own raw `item` instead of an
  `index` back into the caller's `packages_keys`.

### Changed

- **ci**: reusable workflow refs and the Renovate preset pin now point at the
  `2026-08-31` tag of `arillso/.github`. That tag derives the controller Python
  version from the ansible-core branch, so sanity tests run on 3.14 for
  `stable-2.20` and on 3.13 for `stable-2.18`/`stable-2.19` instead of being
  capped at 3.12, and the preset raises the `ansible-core` `allowedVersions`
  ceiling from `<3.14` to `<3.15`.

## [2.0.1] - 2026-08-16

### Fixed

- **roles**: `tuning` and `facts` now read facts through `ansible_facts` instead
  of the auto-injected top-level variables (`ansible_env`, `ansible_os_family`,
  `ansible_processor`, `ansible_devices`, `ansible_interfaces`,
  `ansible_mounts`, `ansible_date_time`). `INJECT_FACTS_AS_VARS` defaults to
  `True` today but is deprecated and drops in ansible-core 2.24, which would
  have broken both roles for anyone who already turned injection off. The
  `gather_subset` filter patterns in `roles/tuning/tasks/system_detection.yml`
  keep the `ansible_` prefix, because they match fact key names rather than
  resolving variables.

### Changed

- **plugins**: `plugins/filter/toml.py` and `plugins/lookup/github_latest_release.py`
  now import `to_text` and `to_native` from
  `ansible.module_utils.common.text.converters` instead of the deprecated
  `ansible.module_utils._text`, which ansible-core removes in 2.24. The APIs are
  identical, so plugin behaviour is unchanged; `.pylintrc` tracks the new module
  path in `ignored-modules`.
- **plugins/filter**: `toml.py` imports `Mapping` from `collections.abc` instead
  of the deprecated `ansible.module_utils.common._collections_compat` shim,
  which ansible-core removes in 2.24.
- **plugins/filter**: dropped the dead `toml` fallback import from `toml.py`.
  `tomli-w` is a hard requirement, so the fallback branch never ran; removing it
  also clears a CodeQL `py/import-own-module` false positive and the
  `import-self` pylint suppression it needed.

### Removed

- **docs**: the `toml` filter no longer documents a `tomli` reading fallback.
  The collection requires ansible-core 2.18+ and Python 3.12+, so stdlib
  `tomllib` is always present and the documented fallback never existed in code.

## [2.0.0] - 2026-08-15

### Security

- **firewall**: the default input chain now rate-limits new SSH connections
  (`firewall_ssh_rate_limit`, default `10/minute` with a burst of 5) and logs
  packets before the chain policy drops them (`firewall_log_drop_prefix`,
  capped by `firewall_log_drop_rate_limit`). The rate limit matches on
  `ct state new` only, so established sessions are never throttled. Hosts that
  legitimately open many short-lived SSH connections (CI runners, bastions)
  should raise `firewall_ssh_rate_limit` rather than remove the rule.

### Added

- **firewall**: rule-level `limit` and `burst` keys are now declared in
  `meta/argument_specs.yml`. The filter plugin already rendered them, but
  argument validation rejected them without the spec entries.
- **Collection metadata**: `meta/runtime.yml` now declares an `action_groups`
  entry (`system`) listing `arillso.system.apt_update_info` and
  `arillso.system.reboot_info`, so consumers can set `module_defaults` for the
  whole group instead of per module.
- **Role docs**: each role README now carries an inline `## Variables` table
  (key variables + defaults sourced from `defaults/main.yml`) and a
  `## Check Mode` section stating the role's `--check` support level, so the
  docs are usable offline without the external guide.
- **Modules**: `apt_update_info` and `reboot_info` DOCUMENTATION now declare an
  `attributes:` block (check_mode `full`, diff_mode `none`), documenting the
  check-mode support the modules already implement.
- Test infrastructure: 14 molecule scenarios (one per role) under
  `extensions/molecule/`, plus a `pytest` unit suite under `tests/unit/`
  covering the filter, lookup, and module plugins. Scenarios that touch
  the kernel (sysctl, swap, ethtool, zram, nftables) use a syntax-only
  `test_sequence` since the docker driver cannot exercise those
  reliably; shared collection requirements live in
  `extensions/molecule/.config/requirements.yml`.
- Test infrastructure: `ansible-test integration` targets for
  `apt_update_info` and `reboot_info` under `tests/integration/targets/`,
  wired into the CI job on pull requests and merges to `main`.
- New `zram` role: compressed RAM swap via the Debian/Ubuntu `zram-tools`
  package. Bootstraps the zram kernel module (incl.
  `linux-modules-extra-<kernel>` on cloud images), validates the
  requested compression algorithm against the kernel, deploys
  `/etc/default/zramswap`, and manages the `zramswap` service.
  Configurable via `zram_percent`, `zram_algorithm`, `zram_priority`,
  `zram_packages`, and `zram_kernel_module_package`. Pairs with the
  `tuning` role for a zram-first layout (set `zram_priority` higher than
  `tuning_swap_priority` so disk swap is the fallback).
- `tuning` role: new `tuning_swap_priority` variable (default `0`,
  backward-compatible) to set the Linux swap priority. The swap file is
  now activated with `swapon -p <priority>` and the `/etc/fstab` entry
  carries `pri=<priority>`, enabling multi-backend layouts such as
  zram-first with disk-swap as a lower-priority fallback.

### Fixed

- `tuning` role: the configuration summary reported the I/O scheduler as
  `unchanged` on every run. The summary read `_tuning_final_io_scheduler`, a
  variable that is never set anywhere in the role, so the
  `| default('unchanged')` fallback always applied even when
  `io_scheduler.yml` had changed the scheduler. The line now reports the
  schedulers actually applied, derived from
  `_tuning_optimized_storage_devices`, so it reflects the resolved value like
  the neighbouring CPU governor line.
- **github_latest_release lookup**: the GitHub API request had no timeout and no
  retry, so network flakiness or a transient `429`/`5xx` aborted the task. The
  request now uses a 10s timeout and retries up to 3 times with a linear backoff
  on `URLError`, socket timeouts, and retryable status codes (429/502/503/504);
  non-retryable errors (e.g. `404`) still fail fast.
- `tuning` role: replace the two swap-validation `fail` tasks with
  `assert`. The previous `when:` lists were AND-joined, but the
  conditions were mutually exclusive (a variable cannot be both
  undefined and `== ""`), so the guards never fired. `assert` makes the
  OR-semantics explicit and reads as a pre-condition.
- `tuning` role: round `current_swap_size` up by 0.5 MiB before the
  byte→MiB conversion. `swapon` reports the swap size minus the mkswap
  header overhead (~4 KB), so a 2048 MiB file read back as 2047 MiB and
  triggered a recreate loop on every run, breaking idempotency.
- `tuning` role: stop backing up the swap file before a resize. Swap
  holds only volatile pages, so the copy preserved nothing usable, while
  each resize wrote a multi-GB `.backup.<epoch>` file that could fill
  small disks and fail the disk-space assertion. Replaced with an
  explicit refusal to shrink an existing swap file.
- `tuning` role: refresh the `swap_file_active` fact to `false` after
  `swapoff` so downstream tasks see the swap as disabled during a
  resize.
- `tuning` role: write the fstab swap entry unconditionally so the
  `pri=` option is reconciled on hosts that already had an `sw 0 0`
  entry. Previously the entry was only added when absent, so the swap
  priority never survived a reboot on the upgrade path.
- `tuning` role: reapply the swap priority at runtime (via
  `swapoff`/`swapon -p`) when it drifts from `tuning_swap_priority` on
  an already-active, correctly-sized swap; a bare `swapon -p` does not
  change the priority of an active device.
- `tuning` role: skip the remove/recreate sequence for an existing but
  inactive swap file (`current_swap_size == ""`), which previously
  rebuilt a correctly-sized file on every run, and only re-run `mkswap`
  on a freshly created file.
- `zram` role: update the apt cache before installing packages (via the
  `packages` role `cache` task), so installs on a freshly provisioned
  host or right after a kernel upgrade no longer fail on a stale index.
- `zram` role: leave `zram_kernel_module_package` empty on Debian, which
  ships the zram module in the stock kernel and has no
  `linux-modules-extra-*` package; the module install is skipped there
  instead of failing with "Unable to locate package".
- `zram` role: load the kernel module with `num_devices=1` so
  `/sys/block/zram0` is guaranteed to exist for the algorithm
  validation, even on hosts that override the modprobe default.
- `tuning` role: split the network sysctl loop into a required and an
  optional task, gated by `_net_sysctl_item.key in
tuning_optional_network_sysctl_params`. The previous single task
  self-referenced its own `register` result inside `failed_when`, which
  relies on subtle ansible-core semantics and was brittle to refactor.
  Optional sysctl misses are now reported via a follow-up debug task.
  Same audit class applied to ethtool, splitting it into required +
  best-effort branches with explicit `failed_when:` semantics.
- `facts` role: report the `Update motd` handler as `changed: true`
  instead of `false`. Handlers only fire when something upstream
  notified them, so the run is by definition not a no-op — the prior
  configuration triggered an update of `/run/motd.dynamic`. Marking the
  run as unchanged hid real configuration drift from the play recap.
- Audit `failed_when: false` across all roles and remove or justify per
  call. Removed from write operations that must fail loudly
  (`tuning/handlers/main.yml`: Reload udev, Enable network tuning
  service, Enable disable-thp service, Restart cpufrequtils, Restart
  cpupower; `tuning/tasks/cpu_governor.yml`: Enable CPU frequency
  service). Kept with explanatory comments on read-only probes,
  best-effort sysfs writes paired with persistent service config, and
  opt-in features (THP sysfs write, fallocate fast-path, I/O scheduler
  sysfs write).

### Changed

- **BREAKING CHANGE — firewall**: the public role variable `firewall` is now
  `firewall_tables`, and the base-level key of the dict passed to the
  `to_nftables_hierarchy` filter changes with it. Rename `firewall:` to
  `firewall_tables:` in inventories, `group_vars`, `host_vars` and playbooks,
  and in any playbook that builds the filter dict by hand. A leftover
  `firewall:` is silently ignored, so the role falls back to its default
  ruleset instead of failing — check for stale keys after upgrading.
  `firewall_global`, `firewall_group` and `firewall_host` are unchanged. With
  the last unprefixed variable gone, `var-naming[no-role-prefix]` is no longer
  skipped in `.ansible-lint` and the collection passes it in full.
- **Makefile**: `lint-ansible`, `lint-python`, `test-unit`, `test-molecule` and
  `test-molecule-%` now print `SKIP: <tool> not installed` and exit 0 when the
  required tool is missing, instead of failing with exit 127. The molecule
  targets additionally skip a scenario when it declares the docker driver and
  the daemon does not answer (the `docker` binary can be present without a
  running daemon); the `zram` and `tuning` scenarios run under the
  `molecule-qemu` (KVM) driver and are therefore never gated on docker, and in
  `test-molecule` a skipped scenario no longer short-circuits the remaining
  ones. This only affects local
  runs on hosts that lack the tooling: CI does not invoke `make`, it calls
  `ansible-lint`, `ansible-test units` and `molecule test` directly through the
  `arillso/.github` reusable workflows, so those gates are unchanged and remain
  the authoritative verification. `lint-yaml`, `format`, `build`, `clean` and
  `install-dev` are untouched, so `make lint` now reaches `lint-yaml` instead of
  aborting at the first missing binary.
- **Molecule (KVM converge)**: the `zram` and `tuning` scenarios now run a real
  converge + idempotence + verify under the `molecule-qemu` (KVM) driver on an
  Ubuntu 22.04 cloud-image VM, instead of the previous docker-driver,
  syntax-only run — a container has no own kernel, so neither role could be
  exercised. `zram` loads the zram module, brings a zram swap device online and
  verifies `/sys/block/zram0`, the `zramswap` service and `/dev/zram0` in
  `swapon`. `tuning` applies the VM-supported subset (sysctls, swappiness, a
  swap file, transparent hugepages) and verifies the sysctl values, the
  drop-in file and the active swap file; GRUB-cmdline (reboot-only) and CPU
  governor / I/O scheduler (virtual-HW dependent) are intentionally not
  asserted. `thermal` stays on the docker driver and syntax-only: a cloud KVM
  guest exposes no real thermal sensors, so a converge would only confirm a
  package install. In CI the kernel-bound scenarios moved into dedicated
  `molecule-zram` / `molecule-tuning` jobs with `driver: qemu` (the reusable
  installs QEMU/KVM only for `driver: qemu`); the remaining docker scenarios
  run in the `molecule` job via an explicit pinned `scenarios:` list, so the
  drivers do not mix within a single job.
- Align the release workflow with the org convention: set
  `name: Release - Ansible Collection`, simplify `run-name` to
  `Release <ref>`, use a `release-<ref>` concurrency group, and pin the
  reusable workflow to `@2026-06-17`.
- `.python-version` `3.14` → `3.13` (org-wide target — `3.14` is rejected by
  `ansible-test`, which supports at most `3.13`).
- **Role metadata**: bump `min_ansible_version` to `"2.18"` across all 15 roles
  to match the collection's `requires_ansible: ">=2.18.0"` (`meta/runtime.yml`).
- **Molecule**: add an `idempotence` step to the `firewall` and `ready` default
  scenarios (the only converge-capable scenarios) so a second converge must
  report `changed=0`.
- **Renovate**: add a `# renovate:` comment to `bitwarden_secrets_version` in
  the argument spec (the regex manager already scans `meta/argument_specs.yml`),
  so the `bws` CLI version is bumped in both `defaults/main.yml` and the spec.
- All roles: consolidate privilege escalation on the principle of least
  privilege. `become` now lives on the single privileged task (the
  `ansible.builtin.systemd` task inside the shared `systemd` sub-role),
  and callers no longer re-declare it. Removed six redundant escalation
  declarations that broadened the `become` surface without effect: five
  `apply: become: true` blocks on the `systemd` includes (one each in
  the `access`, `logging` and `network` roles, and two in the
  `packages` role — the included task already escalates), plus the
  `block`-level `become: true` in the `network` role (every task in
  `resolv.yml`/`netplan.yml` escalates on its own). `apply:`/`block:` escalation applies `become` to _every_
  task in scope; task-level escalation applies it only where it is
  needed. No functional change — the privileged tasks still run as root.
- All roles: rework handlers into a `<role>: <action>` event-bus
  schema. `listen:` becomes the stable contract used by `notify:`
  callers, `name:` becomes a human-readable description of what the
  handler does. The `listen:` namespace (e.g. `access: restart sshd`,
  `facts: restart ssh`, `zram: restart zramswap`) prevents
  cross-role name collisions — previously `Restart ssh service` was
  defined identically in both `facts` and `shell`, and the dispatch
  was ambiguous. Includes the `zram` role's handler so it follows the
  same schema as the rest of the collection.
- `firewall` role: collapse the two near-identical 50-line
  `include_role` blocks in `main.yml` (Tailscale-aware and
  Tailscale-less) into a single block parameterised over the systemd
  unit's `After:`/`Wants:`. Bug fixes previously had to be applied
  twice — and one of them had drifted between branches.
- `packages` role: dispatch repository-key handling per entry via
  `include_tasks`. The old monolithic `keys.yml` (~400 lines, ~10
  shells of nested logic per key type) was refactored into per-key-type
  files (`_keys_normalise.yml`, `_key_apply.yml`) called once per key
  in the list. Per-key includes mean a key-type addition is a new
  file, not another branch in a 400-line conditional.
- CI: switch the molecule job from an in-repo workflow to the reusable
  `arillso/.github/.github/workflows/ci-ansible-molecule.yml` (auto-
  discovers scenarios from `extensions/molecule/`) and pin all four
  reusable workflows (ci, molecule, security-secrets, claude-review)
  to the same `2026-06-12` tag.
- CI/Renovate: close the remaining version-tracking gaps. All 15
  molecule platform images (`geerlingguy/docker-*-ansible`) are pinned
  to `latest@sha256:...`. Tracking is handled by the shared
  `renovate-ansible` preset, which now carries a dedicated `docker`
  customManager for molecule `image:` lines (parses the line directly so
  `currentValue` is the bare tag and `@sha256:...` is the digest — the
  form Renovate's Docker datasource needs to refresh it) plus a
  `pinDigests` rule; the preset pin is bumped to `2026-06-14`. The images
  publish only a `latest` tag, so digest pinning is the only way to track
  them. A local marker-comment approach was tried first but the generic
  comment manager captured `repo:tag` as `currentValue`, which Renovate
  could not resolve ("Could not determine new digest"); the preset-side
  manager needs no markers. Each `python_version` CI input carries a
  `# renovate: datasource=github-releases depName=python/cpython` marker.

## [1.1.6] - 2026-05-17

### Fixed

- `access` role: wrap the `runas` field in the rendered sudoers file in
  parentheses, as required by the sudoers(5) grammar
  (`Runas_Spec ::= '(' Runas_List? (':' Runas_List)? ')'`). The
  `sudoer.j2` template emitted `host=runas` instead of `host=(runas)`,
  so every entry created from `access_sudoers` was syntactically
  invalid: `visudo -cf` rejected the file and the templating task
  failed at deploy time (`access_validate_sudoers` defaults to `true`).
  Hosts that disabled the validate hook would have silently shipped a
  broken sudoers drop-in. Both the user and group branches now render
  `=({{ runas | default('ALL') }})`, so existing example configs like
  `runas: ALL` produce valid syntax without changes. The bug was
  introduced in the access-role rewrite (`ab1b3be`, 2026-01-14) and
  affects all 1.1.x releases up to and including 1.1.5.

## [1.1.5] - 2026-05-15

### Fixed

- `firewall` role: scope nftables flush to managed tables instead of running
  a global `flush ruleset`. Both the rendered `/etc/nftables.conf` and the
  systemd-override `ExecStop` previously wiped _all_ nftables state on each
  reload/restart, including tables managed by other sources (Docker's
  iptables-nft `ip nat` / `ip filter` chains, kube-proxy, manually added
  entries). Container recreates after a firewall handler run failed with
  `iptables: No chain/target/match by that name`. The template now emits an
  empty `table <family> <name> { }` stub before each `flush table` so the
  first apply on a fresh host succeeds, and the systemd `ExecStop` flush
  commands are prefixed with `-` so systemd treats a missing table on stop
  as non-fatal
- `access` role: only set `append` on the `ansible.builtin.user` module when
  `groups` is also defined for the entry. The previous unconditional
  `append` emitted the warning `'append' is set, but no 'groups' are
specified` and would have failed hard once that warning is promoted to an
  error in `ansible-core` 2.14
- All `include_role` calls to the `systemd` role now pass `become: true`
  through `apply:` (in `access/ssh_server`, `logging/rsyslog`,
  `network/resolv`, and both `packages/unattended_upgrades` branches).
  `become` directly on `ansible.builtin.include_role` only escalates the
  include itself, not the tasks inside the included role, so `systemctl`
  tasks ran unprivileged and failed on hosts where the play did not
  globally `become`

## [1.1.4] - 2026-05-02

### Fixed

- `packages` role now stats the target keyring on the host before deciding
  whether to (re-)download armored key material to `/tmp`. The previous
  `is file` Jinja test ran on the controller, so a controller that already
  had the keyring cached would skip the download even when the target was
  fresh, leaving the host without a keyring and the dearmor task without
  its source file
- `packages` role dearmor and keyserver shell tasks no longer use a folded
  scalar (`>-`) with multi-line Jinja path expressions in `cmd:`. The
  more-indented Jinja continuation lines preserved their newlines through
  YAML folding, which split the rendered command into two shell statements
  — `gpg --dearmor -o <path>` (with no stdin redirect, producing an empty
  keyring at exit 0 because of `-o`) and an orphan `< "$_tmp"` redirect.
  The result was a 0-byte keyring file that apt rejected with `NO_PUBKEY`,
  silently breaking package installs (e.g. `alloy` from the Grafana repo).
  Paths are now precomputed via task-level `vars:` and the command body is
  written as a literal block (`|`) with one shell statement per line

## [1.1.3] - 2026-05-02

### Fixed

- Ensure the destination directory exists before deploying systemd unit files in the
  `systemd` role; previously `unit.yml` only worked when `systemd_unit_path` was the
  default `/etc/systemd/system`. Callers passing a drop-in directory such as
  `/etc/systemd/system/<unit>.d` (e.g. the `firewall` role for `nftables.service.d`)
  failed on hosts where the directory did not yet exist

## [1.1.2] - 2026-05-02

### Changed

- Update `arillso/.github` reusable workflows and Renovate preset to v2026-03-25
- Update Python dev dependencies: ansible-lint v26.4.0, ruff v0.15.12, black v26.3.1,
  molecule v26.4.0, pytest v9.0.3, pytest-ansible v26.4.0, pytest-cov v7.1.0

### Fixed

- Align handler notify names in tuning role with handler definitions; the lowercase
  notify entries (`reload systemd`, `enable network tuning service`,
  `enable disable-thp service`) silently never matched the capitalized handlers,
  so the systemd daemon-reload and the network-tuning/disable-thp service activations
  never ran when their templates changed

## [1.1.1] - 2026-03-18

### Added

- Comprehensive argument specs with full option definitions for all roles: access (SSH,
  sudoers, users, groups with nested dict specs), ansible (pipx, timer, retry, debug options),
  bitwarden_secrets (download, retry options), facts (granular collection flags for hardware,
  network, storage, containers), logging (logrotate entries/globals, rsyslog entries/remote
  servers/globals), network (DNS, systemd-resolved, netplan options), packages (proxy, mirror,
  periodic, acquire, pinning, unattended upgrades), python (virtualenv, requirements, dev
  packages), shell (MOTD, prompt, aliases, history, caching options), systemd (unit file
  paths, journald rate limits/forwarding/runtime), thermal, tuning
- Key rotation support for packages role via `packages_keys_force_update` option that
  removes existing keyrings before re-downloading
- New facts collection granularity variables (`facts_system_collect_hardware`,
  `facts_network_collect_interfaces`, `facts_container_collect_inventory`, etc.)
- Explicit key removal task for `state: absent` in packages keys management

### Changed

- Migrate all `apt_key` usage (URL, keyserver, data) to modern `signed-by` keyring approach
  using `get_url`, `gpg --dearmor`, and shell-based keyserver fetching instead of deprecated
  `ansible.builtin.apt_key` module
- Split dearmor operations into separate download and dearmor steps with proper temp file
  cleanup (trap-based)
- Change `packages_apt_force_confdef` default from `true` to `false`
- Update `arillso/.github` reusable workflows to v2026-03-09
- Claude workflow now only triggers on `@claude` mentions in comments (removed
  `pull_request_review` and `issues` triggers)
- Update workflow permissions: `pull-requests` and `issues` changed from `read` to `write`

### Fixed

- Add privilege check with clear error message for cache update in `apt_update_info` module
- Fix formatting in AGENTS.md, renovate.json, and PR template

## [1.1.0] - 2026-03-09

### Added

- Claude AI code review integration for pull requests
- Claude AI workflow for issue and PR comment automation
- CONTRIBUTING.md with development guidelines and coding standards

### Changed

- Migrate CI workflow to reusable org-level workflows from `arillso/.github`
- Migrate publish workflow to reusable `release-ansible-collection.yml`
- Update minimum Python version from 3.11 to 3.12 (required by Sphinx 9.1+)
- Update dependencies: ansible-lint v26.3, black v26, molecule v26, molecule-plugins v25,
  pytest v9, pytest-ansible v26, pytest-cov v7, sphinx v9.1
- Consolidate Python linter configuration into `pyproject.toml`
- Update GitHub Actions dependencies
- Improve README badge formatting with reference-style links
- Update GitHub issue and pull request templates

### Removed

- Remove standalone linter config files (`.flake8`, `.isort.cfg`, `.mypy.ini`,
  `.pylintrc`, `.ruff.toml`, `pyrightconfig.json`, `.yamllint.yml`, `.markdownlint.jsonc`)
- Remove `tomli` runtime dependency (use stdlib `tomllib` with Python 3.12+)
- Remove inaccurate `windows` tag from `galaxy.yml`

### Fixed

- Fix Python plugin lint errors (remove legacy coding comments, `__future__` imports,
  `__metaclass__` assignments, and `object` base class)
- Fix YAML indentation in filter plugin documentation files (2-space to 4-space)
- Fix markdown lint errors in README, AGENTS.md, and template files
- Add `no_log` to user management task when password is defined
- Fix `apt_update_info` module using text progress that pollutes Ansible JSON output

## [1.0.5] - 2026-01-16

### Fixed

- Fix Sphinx documentation build warning for to_toml filter examples
- Convert bare Jinja2 expressions to valid YAML playbook tasks in filter documentation

### Changed

- Improve README.md formatting and installation instructions
- Add requirements.yml installation example to README
- Clarify dependencies section in README

## [1.0.4] - 2026-01-16

### Fixed

- Add `-` prefix to systemd ExecStartPre commands to allow failure without stopping service
- Fix environment variable building by replacing dict2items with keys/zip/values
  for better compatibility
- Ensures git pull and galaxy install failures don't prevent playbook execution

## [1.0.3] - 2026-01-16

### Fixed

- Fix pipx module usage by replacing unsupported parameters (pipx_home, global_bin_dir)
  with environment variables (PIPX_HOME, PIPX_BIN_DIR)
- Resolves error: "Unsupported parameters for (community.general.pipx) module"

## [1.0.2] - 2026-01-16

### Added

- Automatic Galaxy requirements installation for ansible role in both pull and playbook modes
- New variables `ansible_install_collections` (default: true), `ansible_install_roles` (default: false), and `ansible_requirements_file`
- Collections and roles are now automatically installed before playbook execution via systemd ExecStartPre
- GitHub issue templates (bug report, feature request, documentation)
- GitHub pull request template with contribution checklist

### Fixed

- ansible-pull does not automatically install collections/roles from requirements.yml
  (addresses upstream issues #76535 and #70309)

## [1.0.1] - 2026-01-14

### Fixed

- Added missing filter documentation for `from_toml` and `to_nice_toml`
- Resolves ansible-doc errors during Galaxy import

## [1.0.0] - 2026-01-14

### Added

- Added AGENTS.md for AI agent documentation
- Added CLAUDE.md for Claude integration
- Added .editorconfig for editor consistency
- Added .github/CODEOWNERS
- Added .github/renovate.json for automated dependency updates
- Added nftables filter plugin for firewall rule generation

#### New Unified Roles

- **access**: User/group/SSH/sudo management (replaces users, groups, sudoers, ssh)
- **ansible**: Ansible automation with systemd timer (pull/push modes)
- **bitwarden_secrets**: Bitwarden CLI secret management
- **facts**: Extended system facts (cloud, container, security)
- **firewall**: NFTables firewall (replaces iptables)
- **logging**: Log management (replaces rsyslog, logrotate)
- **network**: Network configuration (replaces resolv, netplan)
- **python**: Python & pip management (replaces pip)
- **ready**: System readiness checks
- **shell**: Shell environment & MOTD (replaces motd)
- **systemd**: Systemd service/unit/journald management
- **thermal**: CPU thermal management
- **tuning**: System performance tuning (CPU, IO, network, swap)

#### Enhanced Roles

- **packages**: Massively expanded with APT management, unattended upgrades, keys, repositories
  (integrates apt_cache, apt_configuration, apt_keys, apt_packages, apt_repositories, dnf_packages, chocolatey_packages)

### Changed

- Renamed workflow linter.yml to ci.yml
- Migrated CHANGELOG.rst to CHANGELOG.md
- Updated publish.yml to automatically create GitHub Releases with changelog notes
- Use systemd role for all systemd operations (DRY principle)
- Inline systemd units as structured YAML (remove separate template files)
- Unify defaults/main.yml format (remove banners, keep examples)
- Updated ansible.posix dependency from >=1.4.0 to >=2.0.0
- Removed unused devsec.hardening dependency

### Fixed

- Fixed firewall Tailscale service dependency handling (#82)
- Fixed systemd_journald_runtime variables (#67)

### Security

- Apply `become: true` only at task level (principle of least privilege)
- Remove all block-level privilege escalation
- Fix reserved Ansible variable names (ansible_limit → ansible_host_limit)

### Removed

#### Consolidated Roles

The following roles have been removed and consolidated into new unified roles:

- apt_cache, apt_configuration, apt_keys, apt_packages, apt_repositories → **packages**
- chocolatey_packages, dnf_packages → **packages**
- users, groups, ssh, sudoers → **access**
- iptables → **firewall**
- logrotate, rsyslog → **logging**
- netplan, resolv → **network**
- pip → **python**
- motd → **shell**
- systemd_journald, systemd_service, systemd_unit → **systemd**
- environment, maintenance, reboot, timezone → removed (functionality integrated elsewhere)
- yum_repositories → **packages**

**BREAKING CHANGE:** Many roles have been removed and consolidated into new unified roles.
Users need to migrate to the new role structure. See role documentation for migration guidance.

## Previous Releases

For releases prior to this changelog format change, see: <https://github.com/arillso/ansible.system/releases>

[Unreleased]: https://github.com/arillso/ansible.system/compare/3.0.0...HEAD
[3.0.0]: https://github.com/arillso/ansible.system/compare/2.0.4...3.0.0
[2.0.4]: https://github.com/arillso/ansible.system/compare/2.0.3...2.0.4
[2.0.3]: https://github.com/arillso/ansible.system/compare/2.0.2...2.0.3
[2.0.2]: https://github.com/arillso/ansible.system/compare/2.0.1...2.0.2
[2.0.1]: https://github.com/arillso/ansible.system/compare/2.0.0...2.0.1
[2.0.0]: https://github.com/arillso/ansible.system/compare/1.1.6...2.0.0
[1.1.6]: https://github.com/arillso/ansible.system/compare/1.1.5...1.1.6
[1.1.5]: https://github.com/arillso/ansible.system/compare/1.1.4...1.1.5
[1.1.4]: https://github.com/arillso/ansible.system/compare/1.1.3...1.1.4
[1.1.3]: https://github.com/arillso/ansible.system/compare/1.1.2...1.1.3
[1.1.2]: https://github.com/arillso/ansible.system/compare/1.1.1...1.1.2
[1.1.1]: https://github.com/arillso/ansible.system/compare/1.1.0...1.1.1
[1.1.0]: https://github.com/arillso/ansible.system/compare/1.0.5...1.1.0
[1.0.5]: https://github.com/arillso/ansible.system/compare/1.0.4...1.0.5
[1.0.4]: https://github.com/arillso/ansible.system/compare/1.0.3...1.0.4
[1.0.3]: https://github.com/arillso/ansible.system/compare/1.0.2...1.0.3
[1.0.2]: https://github.com/arillso/ansible.system/compare/1.0.1...1.0.2
[1.0.1]: https://github.com/arillso/ansible.system/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/arillso/ansible.system/releases/tag/1.0.0
