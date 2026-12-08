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
- Role `lab_selfservice`: `lab_selfservice_manage_fapolicyd` (default `false`) restricts members
  of `lab-selfservice` with fapolicyd: they cannot run their own files or hand script files of the
  recognised language types to an interpreter; every deny is scoped to the group's GID. The role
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

### Fixed

- Role `virt_node`: a pool `device` given as a symlink (`/dev/mapper/...`, `/dev/disk/by-id/...`)
  was refused as not a block device.
- Role `firewalld`: `firewalld_ports` were applied only when `firewalld_services` was non-empty.
- Role `firewalld`: `firewalld_unmanaged_objects_clean: true` removed `ssh` from every active zone
  when `firewalld_services` did not declare it. The cleanup now refuses, before the maintenance
  window and any change, to remove `ssh` from a zone; declare `{name: ssh, zone: <zone>}` first.

### Upgrade notes

- `lab_selfservice` requires a self-service release of 0.5 or later: the role installs the
  backup and drift-audit timer units, which only a 0.5 release ships. To deploy a 0.4 release
  (policy schema 2), set `lab_selfservice_backup_timer: false` and
  `lab_selfservice_audit_timer: false`. The first update from 0.4 to a release of 0.5 cannot take
  the automatic backup, because the installed 0.4 has no `backup` command: copy the registry by
  hand first (see the role README).
- On a host that runs libvirt in modular mode, the first `virt_node` run with
  `virt_node_libvirt_mode: auto` stops and disables `libvirtd.service`, `libvirtd.socket`,
  `libvirtd-ro.socket` and `libvirtd-admin.socket` (the monolithic units), and enables the
  modular sockets in `virt_node_modular_sockets`. Both administrators must agree before the first
  run on a production host.
- Keep `firewalld_unmanaged_objects_clean: false` while self-service policy exists; see
  `roles/firewalld/README.md` for what a cleanup does when it is enabled.
