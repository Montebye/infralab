# Changelog

All notable changes to this collection are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.2.0] - unreleased

### Added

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
- Role `virt_node`: libvirt daemon mode detection (`virt_node_libvirt_mode`, a different mode is
  applied only with `virt_node_libvirt_convert: true`), clean guest shutdown
  (`virt_node_guests_parallel_shutdown`, `virt_node_guests_shutdown_timeout`), a persistent
  journal, an optional self-service pool filesystem (`virt_node_selfservice_pool`) and base image
  download with SHA256 verification (`virt_node_images`).
- Role `init`: an optional `uid` for a user and `append_groups`/`groups` handling of supplementary
  groups.

### Changed

- Role `vms` is administrative only. VM names matching the reserved pattern (`^ss-[0-9]+-`) and
  disk paths below `/var/lib/libvirt/images/selfservice` are refused: self-service VMs are
  provisioned by the self-service executor.
- Role `firewalld`: the global cleanup of unmanaged objects (`firewalld_unmanaged_objects_clean`)
  runs inside self-service maintenance when `lab-selfservice-admin` is installed
  (`firewalld_selfservice_admin`) and keeps the rules the service owns.
- Role `init`: the sudoers drop-in is written once, mode 0440 and validated with `visudo`.

### Upgrade notes

- `lab_selfservice` requires a self-service release of 0.4 or later (policy schema 2). The first
  update to a release of 0.5 cannot take the automatic backup, because the installed 0.4 has no
  `backup` command: copy the registry by hand first (see the role README).
- Keep `firewalld_unmanaged_objects_clean: false` while self-service policy exists; see
  `roles/firewalld/README.md` for what a cleanup does when it is enabled.
