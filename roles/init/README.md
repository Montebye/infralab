# init

Base host set-up: users, sudoers, dnf, time, EPEL, packages, hostname and, with `init_hardening: true`,
the hardening in `tasks/hardening.yml`.

## Users

`init_users` has no default: every host's inventory gives its own list, and an empty list stops the
role before any change. The role rewrites `/etc/sudoers.d/init` from this list as a whole, so the list of
a host is the complete set of sudo rules it manages there.

`init_users[].uid` is optional. When given, the role never changes the UID of an account that already
exists: it stops with the account name, its current UID and the requested one. Renumber such an account
by hand. Keep UIDs of hypervisor accounts in the hypervisor group's variables (control:
`group_vars/virt_node/init_users.yml`), not in a group that reaches other hosts.

## sshd hardening and `MaxAuthTries 3`

`init_hardening_sshd_settings` is written to `/etc/ssh/sshd_config.d/00-infralab.conf`, checked with
`sshd -t` and `sshd -T` before sshd is reloaded, and rolled back if either fails. With
`PasswordAuthentication no` every key a client offers that the server refuses counts against
`MaxAuthTries 3`. A client whose ssh-agent or default identity files offer three other keys first is
disconnected with "Too many authentication failures" before the right key is tried. The host is not cut
off, but unattended runs fail. Therefore:

- Ansible must connect with `-o IdentitiesOnly=yes` (control sets it in `ansible.cfg`; add it to
  `ansible_ssh_common_args` when you use another configuration).
- An administrator connects interactively with
  `ssh -o IdentitiesOnly=yes -i <private key> <user>@<host>`, or sets `IdentitiesOnly yes` and
  `IdentityFile <private key>` for the host in `~/.ssh/config`.
