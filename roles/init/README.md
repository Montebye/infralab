# init

Base host set-up: users, sudoers, dnf configuration, chrony and timezone, EPEL, packages, hostname, a
global bash profile and, with `init_hardening: true`, the hardening in `tasks/hardening.yml`. The role
reboots the host only with the tag `init.reboot` and a defined `init_reboot`
(`-t init.reboot -e init_reboot=true`).

## Users

`init_users` defaults to an empty list, and an empty list stops the role before any change: every
host's inventory gives its own list. The role rewrites `/etc/sudoers.d/init` (root, 0440, checked with
`visudo`) from this list as a whole, so the list of a host is the complete set of sudo rules it manages
there. An entry has `name` and optionally `uid`, `key`, `password_hash`, `sudoers_rule`, `groups` and
`append_groups` (default `true`).

The role stops when the account Ansible connects as (`SUDO_USER` of the become session) is not in
`init_users`, or is listed with a `sudoers_rule` other than `ALL=(ALL) NOPASSWD: ALL` (`ALL=(ALL:ALL)`
and `NOPASSWD:ALL` are accepted too), because the new sudoers file would take its passwordless sudo
away. Set `init_allow_password_sudo_for_connecting_user: true` and run with `--ask-become-pass` to
allow it.
Passwords (`password_hash`) are set after the sudoers file is in place, so a first run on a fresh host
keeps the installer's password for sudo until the `NOPASSWD` rule exists.

`init_users[].uid` is optional. When given, the role never changes the UID of an account that already
exists: it stops with the account name, its current UID and the requested one. Renumber such an account
by hand. Keep UIDs of hypervisor accounts in the hypervisor group's variables, not in a group that
reaches other hosts (control: `inventories/production/group_vars/virt_node/init_users.yml`).

`epel-release` is installed with `state: present`: a run never upgrades it.

## Accounts with sudo keep a key login

With `init_hardening` and `init_hardening_sshd` on and `init_hardening_sshd_settings` switching
password logins off (`PasswordAuthentication no`, the default), every account in `init_users` with
a `sudoers_rule` must carry a non-empty `key`;
otherwise the role stops before any change. A second check, at the start of `hardening.yml`, stops the role when the account Ansible connects
as has no key in `authorized_keys` (with `PasswordAuthentication no`), or when the run connects as root
(with `PermitRootLogin no`). The first check lives in `tasks/hardening_admin_keys.yml`:
`hardening.yml` imports it, and control's `hypervisor.yml` runs the same file in its first
validation play, so the hypervisor setup refuses before `virt_node` and `firewalld` change the
host.

## Hardening switches

`init_hardening` (default `false`) enables `tasks/hardening.yml`. Each part has its own switch, all
default `true` and apply only with `init_hardening`:

| Switch | What it does |
| --- | --- |
| `init_hardening_selinux` | Refuses the run unless SELinux is enforcing with the targeted policy, at runtime and in `/etc/selinux/config`. The role never changes the mode. |
| `init_hardening_sshd` | sshd drop-in from `init_hardening_sshd_settings` (below). |
| `init_hardening_sysctl` | Kernel parameters of `init_hardening_sysctl_settings` in `/etc/sysctl.d/60-infralab-hardening.conf`, among them `kernel.yama.ptrace_scope: 1`. |
| `init_hardening_auditd` | Installs and starts auditd. |
| `init_hardening_dnf_automatic` | Installs dnf-automatic and enables its timer for security updates only; it never reboots. |
| `init_hardening_mount_tmp`, `_mount_var_tmp`, `_mount_dev_shm`, `_mount_home` | `nodev,nosuid,noexec` on `/tmp` (tmpfs from `tmp.mount`), `/var/tmp` (bind mount), `/dev/shm` and `/home`. `/home` must already have its own `/etc/fstab` entry, and `/tmp` must have none; otherwise the run refuses. |

`init_hardening_module_blacklist` (`dccp`, `sctp`, `rds`, `tipc`, `cramfs`, `freevxfs`, `jffs2`, `hfs`,
`hfsplus`, `udf`) is written to `/etc/modprobe.d/60-infralab-blacklist.conf` whenever `init_hardening`
is on, and the role refuses a list that contains a module libvirt, firewalld or the bridges need. A
blacklisted module that is already loaded stays until the next reboot; the run prints a warning.
`init_hardening_disable_user_namespaces` (default `false`) is described below.

## sshd hardening and `MaxAuthTries 3`

`init_hardening_sshd_settings` is written to `/etc/ssh/sshd_config.d/00-infralab.conf` (0600). The
file is checked with `sshd -t`, and `sshd -T` must show every setting in effect, before sshd is
reloaded. If either check fails, the previous drop-in is restored (a new one is removed) and the run
fails. The defaults switch off root login, password and keyboard-interactive logins, empty passwords,
agent and X11 forwarding, and set `MaxAuthTries 3`, `LoginGraceTime 30` and
`AuthorizedKeysFile .ssh/authorized_keys /etc/ssh/authorized_keys.d/%u`. The second path holds the
participant keys that the role `lab_selfservice` writes as root, where a participant cannot edit
them; keys in the home keep working. The dict is replaced as a whole: a host that sets its own
`init_hardening_sshd_settings` must include `AuthorizedKeysFile` with both paths, or
`lab_selfservice_account_keys` is refused. With
`PasswordAuthentication no` every key a client offers that the server refuses counts against
`MaxAuthTries 3`. A client whose ssh-agent or default identity files offer three other keys first is
disconnected with "Too many authentication failures" before the right key is tried. The host is not cut
off, but unattended runs fail. Therefore:

The reload of sshd is tracked by the marker `/var/lib/infralab-init/sshd-reload-pending` (directory
root 0700, file root 0600). It is written when the drop-in changed and removed only after sshd has
reloaded, so a run that was interrupted after the change reloads sshd at its next successful run.

- Ansible must connect with `-o IdentitiesOnly=yes` (control sets it in `ansible.cfg`; add it to
  `ansible_ssh_common_args` when you use another configuration).
- An administrator connects interactively with
  `ssh -o IdentitiesOnly=yes -i <private key> <user>@<host>`, or sets `IdentitiesOnly yes` and
  `IdentityFile <private key>` for the host in `~/.ssh/config`.

## User namespaces (`init_hardening_disable_user_namespaces`)

With the switch on the role sets `user.max_user_namespaces = 0`. Rocky ships `irqbalance.service`,
`rdisc.service` and `chrony-wait.service` with `PrivateUsers=yes`, which then fails at start with
`217/USER` and leaves the host `degraded`. `init_hardening_userns_units` lists those units: for each
one that exists on the host the role installs `/etc/systemd/system/<unit>.d/50-infralab-userns.conf`
(`PrivateUsers=no`) before the sysctl, reloads systemd after a change and starts the unit if it is
enabled, so a unit that already failed recovers. With the switch or `init_hardening` off the role
removes the drop-ins and reloads systemd.

Whenever the limit is not wanted (the switch off or `init_hardening` off) the role runs `userns.yml`.
It removes `user.max_user_namespaces` from `/etc/sysctl.d/60-infralab-hardening.conf`
and sets the runtime value to the kernel boot default with `sysctl -w`. It reads that default from
`/proc/sys/user/max_ipc_namespaces`, which the kernel sets to the same value (`max_threads / 2`). A
value that an administrator set by hand elsewhere is reset on every such run.
