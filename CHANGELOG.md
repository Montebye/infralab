# Changelog

All notable changes to this collection are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.2.0] - unreleased

### Added

- Role `init`: with `init_hardening_disable_user_namespaces` the units in `init_hardening_userns_units`
  (`irqbalance`, `rdisc`, `chrony-wait`) get a `PrivateUsers=no` drop-in before the sysctl and are started again.
  With the switch or `init_hardening` off the drop-ins are removed.
- Role `lab_selfservice`: installs an administrator-supplied self-service release of format 2
  through the installer the release carries (installer contract 2), checks the policy before it
  installs it, and configures accounts, enforcement and the network filters around it. See
  `roles/lab_selfservice/README.md`.
  - A changed deployment takes a registry backup (`lab-selfservice-admin backup`) before the
    installer runs, once admission is closed, when the installed release is 0.5 or later.
  - Nightly backup and drift-audit timers, switched by `lab_selfservice_backup_timer` and
    `lab_selfservice_audit_timer`.
  - The backup directory `/var/backups/infralab-selfservice` (root, 0700). `/var/backups` is
    created only when it is absent; an existing one keeps its owner and mode.
- Role `lab_selfservice`: `lab_selfservice_manage_fapolicyd` (default `false`) restricts participants
  with fapolicyd: members of `lab-selfservice-accounts` and `lab-selfservice` cannot run their own
  files or hand script files of the recognised language types to an interpreter; every deny is
  scoped to a group's GID. The role
  trusts the public client of the installed release, reloads fapolicyd on a change and checks the
  restriction with probes on every run; with the switch off it removes its own rules and trust
  file and stops fapolicyd. The participant key tasks run pipelined.
- Role `virt_node`: libvirt daemon mode detection (`virt_node_libvirt_mode`, a different mode is
  applied only with `virt_node_libvirt_convert: true`), clean guest shutdown
  (`virt_node_guests_parallel_shutdown`, `virt_node_guests_shutdown_timeout`), a persistent
  journal, optional self-service pool filesystems per storage class
  (`virt_node_selfservice_pools`, `virt_node_selfservice_default_pool`) and base image download
  with SHA256 verification (`virt_node_images`).
- Storage classes for self-service disks (separate pools with separate budgets): role `virt_node`
  mounts one pool per class, the default class on `/var/lib/libvirt/images/selfservice` and any
  other on `/var/lib/libvirt/images/selfservice-<class>`; role `lab_selfservice` takes
  `lab_selfservice_storage_classes` (default `[ssd]`) and `lab_selfservice_default_storage_class`
  (default `ssd`), validates them, includes them in the deployment intent, writes them to
  `settings.json`, and checks, creates and labels every class root. The role requires a service
  release that reads these settings.
- Role `init`: an optional `uid` for a user and `append_groups`/`groups` handling of supplementary
  groups.
- Role `init`: optional host hardening (`init_hardening`, default `false`), each part behind its own
  switch: SELinux enforcing/targeted check, sshd drop-in checked with `sshd -t` and `sshd -T` before
  the reload with a guard against locking out the connecting account, kernel parameters, a module
  blacklist, auditd, dnf-automatic for security updates without reboot, and `nodev,nosuid,noexec`
  on `/tmp` (tmpfs), `/var/tmp` (bind), `/dev/shm` and `/home`.
- Role `firewalld`: `firewalld_services_absent` removes listed services per zone in runtime and
  permanent configuration (never `ssh`).
- Role `virt_node`: images can come from the controller (`from_controller: true`); image
  directories are created; the default package list covers a minimal Rocky Linux 9.

### Changed

- Role `vms` refuses disk paths under every self-service root, `selfservice` and
  `selfservice-<class>` (class names `^[a-z][a-z0-9]{0,15}$`); siblings such as
  `selfservice-backup.qcow2` still pass.
- Role `virt_node`: `virt_node_selfservice_pool` is replaced by `virt_node_selfservice_pools`
  (a map from class to `device` or `file`) plus `virt_node_selfservice_default_pool`. There is no
  compatibility shim: a host that still sets the old variable fails the role with a message naming
  the replacement.
- Role `vms` is administrative only. VM names matching the reserved pattern (`^ss-[0-9]+-`) and
  disk paths below `/var/lib/libvirt/images/selfservice` are refused: self-service VMs are
  provisioned by the self-service executor.
- Role `firewalld`: the global cleanup of unmanaged objects (`firewalld_unmanaged_objects_clean`)
  runs inside self-service maintenance when `lab-selfservice-admin` is installed
  (`firewalld_selfservice_admin`) and keeps the rules the service owns.
- Role `init`: the sudoers drop-in is written once, mode 0440 and validated with `visudo`.
- Role `virt_node`: with `auto` and no libvirt mode running (a fresh install), the mode whose
  units are enabled is taken when exactly one is.
- Role `init`: refuses to change the UID of an account that already exists.
- Role `init`: `init_users` defaults to an empty list (no placeholder `admin` account), and an empty
  list is refused before any change.
- Role `init`: passwords from `init_users` are set after the sudoers file, so the first run on a fresh
  host keeps the installer's password for sudo until the `NOPASSWD` rule is in place.
- Roles `virt_node` and `lab_selfservice`: `tar` is installed and required by the preflight; a minimal
  Rocky Linux 9 has none, and the release archive is unpacked with it.
- Role `virt_node`: a pool `device` must lie under `/dev/mapper/`, `/dev/disk/by-id/` or
  `/dev/disk/by-uuid/` and must not be mounted elsewhere.
- Role `firewalld`: a service listed in both `firewalld_services` and `firewalld_services_absent` is
  refused.
- Role `lab_selfservice`: `lab_selfservice_settings` accepts `guest_agent_timeout_seconds`
  (10–900), the administrator range of the service setting.
- Role `init`: `epel-release` is installed with `state: present`, so a run never upgrades it.
- Role `init`: the check that every account with sudo keeps a key login when sshd password logins
  are switched off moves to `tasks/hardening_admin_keys.yml`; `hardening.yml` imports it, and
  control's `hypervisor.yml` runs it in its first validation play, before any change.

### Fixed

- Role `virt_node`: a pool `device` given as a symlink (`/dev/mapper/...`, `/dev/disk/by-id/...`)
  was refused as not a block device.
- Role `firewalld`: `firewalld_ports` were applied only when `firewalld_services` was non-empty.
- Role `firewalld`: `firewalld_unmanaged_objects_clean: true` removed `ssh` from every active zone
  when `firewalld_services` did not declare it. The cleanup now refuses, before the maintenance
  window and any change, to remove the `ssh` service, any rich rule naming `service name="ssh"`, or
  any TCP port or port/forward-port rich rule covering port 22 or any port declared by `sshd -T`
  or the inventory (`ansible_port`, `firewalld_ssh_ports`, `init_hardening_sshd_settings.Port`).
- Role `lab_selfservice`: any failure after the admission decision (drain through timers) now
  closes admission (removes the marker and writes the closed Polkit rule) and re-raises while
  preserving the receipt.
- Role `lab_selfservice`: `lab_selfservice_protected_accounts` is now refused unconditionally
  whether or not `lab_selfservice_manage_accounts` is enabled; `policy.yml` runs
  `lab-selfservice-admin account-check` before `gpasswd` regardless of
  `lab_selfservice_manage_enforcement`; `fapolicyd.yml` checks every member of the restriction
  group (supplementary and primary GID) with `account-check` before installing or configuring
  fapolicyd.
- Role `lab_selfservice`: fapolicyd denies and the Polkit deny block are now scoped to a separate
  restriction group `lab-selfservice-accounts` holding every policy user (enabled or disabled),
  created by the role whether or not it manages accounts; `lab-selfservice` stays the admission
  group.
- Role `lab_selfservice`: all `become_user` key tasks now run with `PYTHONNOUSERSITE=1` and a 60 s
  timeout, and their results are not registered.
- Role `lab_selfservice`: with `lab_selfservice_account_keys` set, the run requires
  `kernel.yama.ptrace_scope` 1 or more before any account change, so no other process of a
  participant can attach to a module that runs as that participant and forge the facts it returns.
  Role `init` sets 1 with `init_hardening` and `init_hardening_sysctl`.
- Role `lab_selfservice`: the fapolicyd denies, the fapolicyd guards and probes and the Polkit deny
  block name both `lab-selfservice-accounts` and the admission group `lab-selfservice`, so a session
  opened before a host moved to the two-group model is restricted too.
- Role `lab_selfservice`: the two closing steps of the fail-closed rescue are independent; the
  closed Polkit rule is written even when the marker removal fails, and the play still fails.
- Role `firewalld`: the cleanup guard also refuses to remove an undeclared service whose ports
  (`firewall-cmd --permanent --service=<name> --get-ports`, new `firewalld_cmd_binary`; a service
  that cannot be read stops the cleanup) cover a protected SSH port, an undeclared accept rich rule
  without a service, port, protocol, ICMP, forward-port, source-port or masquerade element, and
  takes protected ports from `listenaddress host:port` of `sshd -T` as well.
- Role `virt_node`: `pool_item.yml` now refuses before any change when the pool root is already a
  mountpoint whose source does not match the configured block device (major:minor).

### Upgrade notes

- `lab_selfservice` requires a self-service release of 0.5 or later: the role installs the
  backup and drift-audit timer units, which only a 0.5 release ships. To deploy a 0.4 release
  (policy schema 2), set `lab_selfservice_backup_timer: false` and
  `lab_selfservice_audit_timer: false`. The first update from 0.4 to a release of 0.5 cannot take
  the automatic backup, because the installed 0.4 has no `backup` command: copy the registry by
  hand first.
- On a host that runs libvirt in modular mode, the first `virt_node` run with
  `virt_node_libvirt_mode: auto` stops and disables `libvirtd.service`, `libvirtd.socket`,
  `libvirtd-ro.socket` and `libvirtd-admin.socket` (the monolithic units), and enables the
  modular sockets in `virt_node_modular_sockets`. Both administrators must agree before the first
  run on a production host.
- Keep `firewalld_unmanaged_objects_clean: false` while self-service policy exists; see
  `roles/firewalld/README.md` for what a cleanup does when it is enabled.
- Deploy self-service release 0.9 only with this collection: its `audit --deployment` requires the
  group `lab-selfservice-accounts`, which older collections do not create, so an older collection
  leaves admission closed. Sessions opened before the first run keep the groups of their login
  until they end; a participant whose sessions predate the move is restricted through
  `lab-selfservice`, which the denies now name too. A user disabled in the policy before the move
  held neither group in such a session: end its sessions with `loginctl terminate-user <user>`.
- With `lab_selfservice_account_keys` set, the host needs `kernel.yama.ptrace_scope` 1 or more
  (role `init` with `init_hardening` and `init_hardening_sysctl`); otherwise the run stops before
  any account change.
