# lab_selfservice

Deployment role for Rocky Linux 9 with SELinux enforcing. It installs an administrator-supplied
self-service release (release format 2) with the installer the release carries (installer
contract 2), then configures the host around it. The role holds no payload file names, versions or
launchers, with three exceptions: it reads the release version of the installed manifest (step 3),
and the fapolicyd tasks name the public client paths (`/usr/local/bin/labctl`, and the
`/opt/infralab-labctl/` and `/usr/local/bin/` prefixes they select from the installed manifest).
Everything installed below `/opt`, `/usr/local` and `/usr/share/polkit-1/actions` comes from the
archive.

## Inputs

These variables are the only inputs. Every other variable the role uses is internal and starts with
`_lab_`. Extra vars outside the documented inputs are unsupported, because Ansible ranks extra vars
above every variable the role sets. A `lab_selfservice_` variable not listed here is ignored, by the
deployment digest too.

- `lab_selfservice_release_archive`: absolute controller path of the reviewed archive. Only its
  content counts; the path is excluded from the deployment digest. The release must be 0.5 or
  later, because the role enables the backup and audit timers that 0.5 introduced.
- `lab_selfservice_release_sha256`: SHA256 of that archive. It identifies the release; a version
  number does not.
- `lab_selfservice_policy`: the complete administrative policy, installed as
  `/etc/infralab-selfservice/policy.json` (0600). The service accepts only `schema_version: 3`
  (`infralab_selfservice/policy.py`). Every `images` entry carries `sha256`, the reviewed SHA256 of
  the image (64 lowercase hexadecimal characters). `disk_gib` is a map from storage class to GiB.
  `shared_destinations` lists the networks every participant may reach (`[]` for none).
  `lab-selfservice-admin policy check` validates the policy against the storage classes below.
- `lab_selfservice_settings`: optional service settings, default `{}`, every value an integer
  (table below). The role refuses any other key, value or type before it changes anything,
  admission included (step 1). It adds `schema_version: 1` (do not set it yourself) and installs
  `/etc/infralab-selfservice/settings.json` (0600), which `lab-selfservice-admin` reads for every
  command. The three `participant_*` values also set the participant slice limits.
- `lab_selfservice_storage_classes` (default `[ssd]`) and `lab_selfservice_default_storage_class`
  (default `ssd`): the storage classes of the disk pools (1 to 8 unique names matching
  `^[a-z][a-z0-9]{0,15}$`) and the default among them. The role writes them to `settings.json` as
  `storage_classes` and `default_storage_class`; do not put them in `lab_selfservice_settings`,
  which takes integers only. The default class owns `/var/lib/libvirt/images/selfservice`, every
  other class owns `/var/lib/libvirt/images/selfservice-<class>`. Each root must be a mounted
  dedicated filesystem (role `virt_node`, `virt_node_selfservice_pools`; its
  `virt_node_selfservice_default_pool` must equal the default class). Both variables are part of the
  deployment intent: changing them closes admission for that run. Do not change the default class
  once VMs exist; the service refuses VM rows whose class has no root.
- `lab_selfservice_required_protected_ports`: ports the policy's `protected_ports` must contain,
  default `[]`, integers. The service itself requires no particular ports.
- `lab_selfservice_required_protected_networks`: networks the policy's `protected_networks` must
  list, default `[]`. The check is exact membership of the string, so write each entry in canonical
  form (`192.168.0.0/24`) exactly as the policy lists it. A broader protected network that contains
  an entry does not satisfy it: a policy that protects `192.168.0.0/16` must also list
  `192.168.0.0/24` when that is required.
- Flags (`defaults/main.yml`). `lab_selfservice_install` defaults to `true`; every other flag
  defaults to `false`: `lab_selfservice_enabled`, `lab_selfservice_manage_enforcement`,
  `lab_selfservice_manage_network_guard`, `lab_selfservice_manage_accounts`,
  `lab_selfservice_allow_dirty_release`, `lab_selfservice_disk_budget_confirmed`,
  `lab_selfservice_management_protection_confirmed`, `lab_selfservice_access_audit_confirmed`.
  Each must be a real boolean: the first task refuses a string, number or null, so pass
  `-e '{"lab_selfservice_enabled": false}'` or a vars file, not `-e name=false`.
- `lab_selfservice_allow_dirty_release` (default `false`, real boolean, part of the deployment
  intent): `files/verify-release.py` refuses a release whose manifest says `source.dirty: true`
  (built from a working tree that differs from its commit) unless this is `true`. For test
  inventories only.
- `lab_selfservice_manage_fapolicyd` takes three values, not a boolean flag. `true` manages
  fapolicyd as described below. The string `absent` removes this role's fapolicyd rules and trust
  file and stops and disables fapolicyd, as the switch-off did before. `false` (default) or unset
  leaves fapolicyd exactly as it is: no task touches it. Any other value (a string such as
  `"true"`, a number, null) is refused with the input checks, before admission closes.
- `lab_selfservice_backup_timer` and `lab_selfservice_audit_timer` (default `true`, real booleans,
  part of the deployment intent): enable and start, or disable and stop,
  `infralab-selfservice-backup.timer` (03:15, runs `lab-selfservice-admin backup`) and
  `infralab-selfservice-audit.timer` (04:15, runs plain `lab-selfservice-admin audit`, the drift
  audit; exit status 3 marks the unit failed). Both add up to 900 s of random delay. The role never
  runs the drift audit itself: `audit --deployment` means runtime and access checks.
- `lab_selfservice_manage_accounts` (default `false`): when `true`, the role creates or completes
  the policy users after it installs the checked policy and before it sets the group membership
  (`tasks/accounts.yml`). It also refuses a key owner that is not a policy username, a UID outside
  1000-59999, and a key that is not one plain public key line (no options, no newline). An
  existing account must already have the policy UID; the role never changes a UID and never
  removes an account. Before it changes any account it runs `lab-selfservice-admin account-check`
  for every existing policy account, so an account in a privileged group stops the run instead of
  losing its groups. Each user gets shell `/bin/bash`, a home directory and, with `append: false`,
  both `lab-selfservice` and `lab-selfservice-accounts` when `enabled`, or `lab-selfservice-accounts`
  alone otherwise. Disabling a user in the policy therefore revokes admission without lifting the
  fapolicyd or Polkit denies. Removing a user from the policy takes it out of both groups instead:
  the denies are lifted while its shell and keys stay. Retire a participant with `enabled: false`.
  For an existing account with `enabled: false` the role also ends its sessions and user manager
  (`loginctl terminate-user`; "not logged in or lingering" is not an error) and switches off its
  lingering (`loginctl disable-linger`, only when `/var/lib/systemd/linger/<name>` exists). An
  account removed from the policy is not handled, because the role does not track it. The role does
  not lock the login: to stop a disabled account from logging in again, expire it (`chage -E 0`).
- `lab_selfservice_protected_accounts` (default `[]`; the test profile lists `akuznetsov`,
  `cloudlab`, `root`): a policy username in this list is refused before any change, whether or not
  `lab_selfservice_manage_accounts` is `true`.
- `lab_selfservice_account_keys` (default `{}`, used only with `lab_selfservice_manage_accounts`):
  map of policy username to a list of SSH public key lines. Root writes one file per account,
  `/etc/ssh/authorized_keys.d/<name>` (root:root 0644, the whole file is the listed keys), after it
  creates the directory (root:root 0755). No task runs as a participant, because the participant
  controls its home. The file of a policy account that has no entry in the map is removed; other
  files of the directory are never touched. Keys already in `~/.ssh/authorized_keys` keep working,
  because sshd reads the home file first; the role does not remove them, so removing a key from the
  map does not revoke a copy in the home. In check mode `sshd -T` is not run and the files are
  reported, not written.
  - Before any account change the run reads `sshd -T -C user=<account>,host=localhost,addr=127.0.0.1`
    for every account that has keys and refuses, with no change made, when `AuthorizedKeysFile`
    of any of them does not list `/etc/ssh/authorized_keys.d/%u`. Run role `init` with `init_hardening` first: its
    `init_hardening_sshd_settings` default sets `AuthorizedKeysFile .ssh/authorized_keys
    /etc/ssh/authorized_keys.d/%u`.
  - The role also refuses a key owner that is not a policy username, a UID outside 1000-59999 and a
    key that is not one plain public key line (`tasks/inputs.yml`).
- `lab_selfservice_manage_fapolicyd` (default `false`; `tasks/fapolicyd.yml`): when `true`, members
  of the restriction group `lab-selfservice-accounts` (every policy user, enabled or disabled) and of
  the admission group `lab-selfservice` cannot run their own files (`./x`, `ld.so ./x`, untrusted
  shared libraries) and cannot hand script files of the recognised language types to an interpreter
  (`python3 x.py`, `bash x.sh`, `perl x.pl`). This raises the bar; it is not a boundary. Arbitrary
  code stays reachable through trusted interpreters, and the boundary remains the executor's checks
  (`docs/security.md` of the service repository, invariants 1-12).
  - Rules. The role installs the `fapolicyd` package, sets `permissive = 0` and
    `trust = rpmdb,file` in `fapolicyd.conf`, removes the package's default rules (they deny
    untrusted programs to every account, Ansible's modules included) except `10-languages.rules`,
    and writes `rules.d/50-infralab-selfservice.rules`. Every deny is written once for the GID of
    `lab-selfservice-accounts` and once for the GID of `lab-selfservice` (supplementary membership
    counts); the last rule allows everything else. The admission group is named too because a
    process keeps the groups of its login: a session opened before a host moved to the two-group
    model holds only `lab-selfservice` until it ends. The Polkit deny block names both groups for
    the same reason.
  - Who is restricted. Only processes that hold one of the groups. Root, administrators, libvirt,
    QEMU and the executor behind `pkexec` are not. No Ansible task of this role runs as a
    participant: the keys are written by root (see `lab_selfservice_account_keys`).
  - Trust file. `trust.d/infralab-selfservice` lists the public client of the installed release
    (`/opt/infralab-labctl/**` and `/usr/local/bin/*` from the manifest, measured on the host). It
    is rewritten on every run, so an upgrade replaces it. The rules are parsed together with
    `10-languages.rules` before they are installed, and `fagenrules` keeps the previous
    `compiled.rules` when the merged set fails.
  - Reload. A changed configuration, rule set or trust file reloads fapolicyd with SIGHUP
    (fapolicyd 2.0 reloads configuration, rules and trust database without dropping its fanotify
    marks, so there is no window without enforcement). The run then waits up to 60 seconds until
    `fapolicyd-cli --check-status` reports a new config, ruleset and trust database generation. A
    reload that a failed or interrupted run did not finish is kept as the root-only marker
    `/var/lib/infralab-selfservice/fapolicyd-reload-pending` (0600). It is written as soon as the
    configuration, rules or trust file changed and removed only after the generations check
    passed; the next run reloads while it exists, even when nothing changed. A daemon that was not
    running is started fresh and loads everything without a reload (a running one that is only
    enabled is reloaded).
  - Refusals before fapolicyd is installed or changed: either group has GID 0; either group holds
    the connecting account or any protected account; a member of either group (supplementary or
    primary GID) fails `lab-selfservice-admin account-check`; `/etc/fapolicyd/fapolicyd.rules`
    exists; a rule file is neither the package's nor the role's, or `10-languages.rules` is missing.
  - Probe. Last, `nobody` holding one of the two groups as a supplementary group, once per group,
    must run `labctl --help` and must be refused (EPERM) `ld.so /usr/bin/true`, a shell script and a
    Python script. Each probe runs under `timeout` and a task timeout, and the probe scripts are
    removed. Denials are logged by fapolicyd (`journalctl -u fapolicyd`). The tasks are skipped in
    `--check`.
  - Not closed: code given to an interpreter on its command line or stdin (`python3 -c`, `bash -c`,
    `bash < file`); text without a shebang that fapolicyd types as `text/plain` (`bash file`);
    native code that a trusted interpreter writes to memory and executes (`memfd_create` and
    `execve` of `/proc/self/fd/N` from `python3 -c`; the memfd mount is not watched); input types
    outside `%languages`, such as a zip archive (`python3 app.zip`). A deny by file type would also
    miss zips that the type detection calls `application/octet-stream`. Files in a tmpfs mounted inside a user and
    mount namespace (`unshare -Urm`) are not watched by fapolicyd and are not `noexec`;
    `init_hardening_disable_user_namespaces: true` (role `init`) closes this.
  - fapolicyd fails open: `systemctl stop fapolicyd` lifts the restriction at once, and the next run
    with the switch on starts it again. `permissive = 1` only logs until the next run. With the
    switch `false` and this role's rules or trust file present (it managed fapolicyd before), the
    run stops and disables fapolicyd and removes those two files. The package, its configuration
    and the removed package rules stay as they are; put rules in `rules.d` before starting
    fapolicyd again. Without those files the run changes nothing.

Service settings (every value an integer):

| Key | Default | Range |
| --- | --- | --- |
| `command_timeout_seconds` | 120 | 10-3600 |
| `provision_timeout_seconds` | 900 | 60-7200 |
| `stop_timeout_seconds` | 90 | 10-900 |
| `guest_agent_timeout_seconds` | 15 | 10-900 |
| `participant_cpu_quota_percent` | 100 | 10-6400 |
| `participant_memory_max_mib` | 512 | 128-1048576 |
| `participant_tasks_max` | 128 | 16-65536 |
| `lock_wait_seconds` | 120 | 1-3600 |
| `operation_retention_days` | 180 | 1-3650 |
| `orphan_pending_hours` | 24 | 1-8760 |
| `rate_limit_per_hour` | 240 | 10-100000 |
| `console_tail_bytes` | 65536 | 1024-1048576 |
| `backup_keep` | 14 | 1-365 |

`lock_wait_seconds` bounds how long a participant request waits for the registry lock.
`operation_retention_days` is the age after which failed operations that reserved nothing, and the
command and crash logs, are pruned. `orphan_pending_hours` is the age after which a pending
operation that reserved nothing is closed. `rate_limit_per_hour` is the number of new operations
one account may start per hour (a replay of an existing operation is not counted).

Variables may be templates; the deployment digest is computed from their resolved values. A
setting's value must still render as an integer: a literal integer, a bare reference to an integer
variable such as `"{{ keep }}"` and a reference to a whole settings mapping are accepted, while a
filter expression such as `"{{ keep | int }}"` renders a string and is refused.

No input is a secret, and the role uses no `no_log`. Keep credentials out of these variables.

## What the role does, in order

1. Refuses any flag that is not a real boolean. Requires Rocky 9 and enforcing SELinux. For
   activation it also requires `lab_selfservice_install` and the three `*_confirmed` flags
   (`lab_selfservice_manage_enforcement` is required in step 8). When installing, it then checks
   the inputs before it changes anything, admission included: absolute archive path, SHA256,
   policy users with plain lowercase usernames, integer UIDs (they become command arguments) and
   a real boolean `enabled`, no protected account among the policy users, settings (keys and
   ranges above, no `schema_version`), storage classes, a valid `sha256` in every policy image,
   lists for the two `lab_selfservice_required_protected_*` inputs and for the policy's
   `protected_ports` and `protected_networks`, every required port in the policy's
   `protected_ports`, and every required network, as the exact string, in its `protected_networks`.
2. Computes the deployment digest over the resolved values of the inputs above except the archive
   path. When nothing changed and self-service stays enabled, it runs
   `lab-selfservice-admin verify-install` and, when that passes, `audit --deployment`. When the
   digest differs from `/etc/infralab-selfservice/deployment-receipt`, self-service is disabled,
   the administrator command is missing, `verify-install` does not pass (any non-zero exit) or the
   audit fails, it removes the admission marker `/etc/infralab-selfservice/enabled` and closes the
   Polkit gate (`/etc/polkit-1/rules.d/50-infralab-selfservice.rules`) first, so the installer
   never replaces files while participants are admitted. A failed audit (a hand-broken
   `policy.json` fails it too) then stops the play with admission closed; fix the cause and run the
   role again. A failed `verify-install` instead lets the run repair the installation. A changed
   digest also removes the receipt before the first change, so after a failed run that changed the
   intent the next run takes this closed path again; a failed run of an unchanged deployment, its
   audit included, keeps the receipt.
   Every step after this decision (steps 3-11, drain through timers) runs inside a fail-closed
   block: any failure removes the admission marker, writes the closed Polkit rule, keeps the
   receipt as it is and re-raises. The two closing steps are independent: the closed rule is
   written even when the marker removal fails, and the play still fails. A host that becomes
   unreachable inside the block is not rescued, so neither closing step runs: admission stays as
   step 2 left it (closed when the intent changed or the audit failed, open otherwise) until the
   next run.
3. Runs `lab-selfservice-admin check --wait 300` when the administrator command exists. It waits at
   most 300 s for the registry lock, so running operations finish before anything changes; any
   failure stops the play. The role reads `service_version` from
   `/opt/infralab-selfservice/release-manifest.json`: an installed release older than 0.3 gets
   plain `check`, which has no `--wait`. A manifest that cannot be read or names no `X.Y.Z` version
   stops the play.
   It then runs `lab-selfservice-admin status` up to 30 times, 10 s apart, until no unresolved
   operation of `vm.start`, `vm.stop`, `vm.poweroff`, `vm.reboot` or `vm.reset` is left: such an
   operation in its guest wait holds no registry lock, so `check` does not wait for it. After
   300 s the play stops with the operation IDs and admission stays closed.
   It also creates the backup directory `/var/backups/infralab-selfservice` (root, 0700) used by
   the backup command and the timer. `/var/backups` is created (root, 0755) only when it is absent;
   an existing one keeps its owner and mode.
   On a changed deployment, once the drain passed and nothing has changed yet, it runs
   `lab-selfservice-admin backup` when the registry exists and the installed release is 0.5 or
   later (older administrator commands have no `backup`). It runs after the receipt removal and
   the closed gate, so no participant request changes the registry meanwhile, and before the
   installer swaps trees or migrates. An unchanged run takes no backup (it keeps `changed=0`), and
   neither does `--check`. A failed backup stops the play with admission closed.
4. Preflight: required RPMs, the mounted pool `/var/lib/libvirt/images/selfservice`, the mounted
   pool `/var/lib/libvirt/images/selfservice-<class>` of every other storage class, each policy
   image file matching its `sha256`, an executable `/usr/bin/genisoimage` and a real Linux bridge
   for every policy network.
5. Install:
   - creates `/var/lib/infralab-selfservice` (0700), `/etc/infralab-selfservice` (0755), the pool
     directory and the pool directory of every other storage class (0711),
     `/var/log/libvirt/qemu/selfservice` (0700) and `/var/lib/infralab-selfservice/releases` (0700);
     a symbolic link or a file in place of any of them stops the play;
   - checks the release record `releases/installed` before anything is copied;
   - copies `files/verify-release.py` to `/var/lib/infralab-selfservice/verify-release.py` and the
     archive to `releases/<sha256>.tar.gz` (both 0600), and verifies the SHA256, the format and
     every member before extraction;
   - extracts into a fresh `releases/<sha256>/`; an earlier extraction is always discarded;
   - runs `/usr/bin/python3 -IB releases/<sha256>/installer/install.py apply --staging
     releases/<sha256>` as root. The installer takes the registry lock (at most 120 s), swaps the
     trees, writes the single files, removes what the release no longer contains, restores the
     SELinux labels of what it installed and proves the result against the manifest. Its `changed`
     decides whether the task changed. Its file lists are not printed at the default verbosity;
   - records the installed and the previously installed SHA256 in `releases/installed` and removes
     every other entry directly below `releases/`; links are removed, never followed;
   - reloads systemd (`daemon_reload`) whenever the installer reported a change, so units of the
     release such as `infralab-selfservice.slice` are loaded before admission can reopen;
   - restores the label of each pool directory and of `/var/log/libvirt/qemu/selfservice` itself,
     never recursively: libvirt owns the labels of guest disks.
   The verifier gets `true` or `false` from `lab_selfservice_allow_dirty_release` as its third
   argument.
6. Installs `settings.json`, then the policy through the template's `validate:`, which runs
   `lab-selfservice-admin policy check` on the candidate: a policy the service refuses is never
   installed, and the play stops before any account or group change. A `--check` run does not
   validate. With `lab_selfservice_install` it then loads the host egress filter (described in
   step 11, but run here, before any account exists or can log in). With
   `lab_selfservice_manage_accounts` it then runs `lab-selfservice-admin
   account-check USER UID` for every existing policy account, creates the groups
   `lab-selfservice` and `lab-selfservice-accounts` and the policy accounts, and installs their
   keys (see Inputs). Right after creating the accounts it removes their lines (by name or UID)
   from `/etc/subuid` and `/etc/subgid`: `useradd` gives every new account a subordinate ID range,
   and a participant without one can map only its own UID with `newuidmap`, so every process of
   a participant keeps the UID the host egress filter (step 11) matches. Next, `policy.yml`
   creates both groups (whether or not account management is on), verifies the bound UIDs, runs
   `lab-selfservice-admin account-check USER UID` for every
   policy user regardless of `lab_selfservice_manage_enforcement`, and sets the exact membership of
   `lab-selfservice` (enabled users) and `lab-selfservice-accounts` (all policy users, enabled or
   disabled).
   `account-check` refuses a UID outside 1000..60000 and membership in `wheel`, `libvirt`, `kvm`,
   `disk`, `qemu`, `adm` or `systemd-journal`, and refuses `sudo` rights.
   Last, it lists every policy username in `/etc/cron.deny` inside the block
   `# BEGIN infralab-selfservice participants` ... `# END infralab-selfservice participants`
   (created root, 0600 when absent); the administrators' lines outside the block stay as they are.
   The Polkit gate rule (`access.rules.j2`) also denies `org.libvirt.unix.manage`, `org.libvirt.unix.monitor`,
   `org.fedoraproject.FirewallD1.config`, `org.freedesktop.policykit.exec` and
   `org.freedesktop.login1.set-self-linger` to both participant groups.
7. Runs `lab-selfservice-admin migrate` on every installing run. It brings the registry to the
   schema of the installed release, with a backup, and reports a change only when a step ran; at
   the current schema it changes nothing. Every other command that opens the registry refuses
   another schema, and `migrate` needs the installed policy, so it runs here, before any of them.
   On a changed run admission is closed at that point, and a failing `migrate` leaves it closed.
   The next run then stops at its first `check`, which refuses the older schema: fix the cause,
   run `/usr/local/sbin/lab-selfservice-admin migrate` as root (it backs up the registry first) and
   run the role again. A failure after the installer swapped the trees and before `migrate` (the
   rest of step 5, or step 6) needs the same manual `migrate`, because the next run's drain refuses
   the old schema.
8. Enforcement. With `lab_selfservice_enabled` it requires `lab_selfservice_manage_enforcement`.
   With `lab_selfservice_manage_enforcement` it refuses privileged accounts through
   `lab-selfservice-admin account-check USER UID` before any restriction, then writes the
   participant slice drop-ins (`CPUQuota`, `MemoryMax`, `MemorySwapMax=0`, `TasksMax`, from the
   `participant_*` settings) as `/etc/systemd/system/user-<uid>.slice.d/50-selfservice.conf`,
   writes the KVM udev rule `/etc/udev/rules.d/99-infralab-selfservice-kvm.rules` and restricts
   `/dev/kvm` to root and group `kvm` (0660).
9. Runs `lab-selfservice-admin check --wait 300`, then `verify-install` (the installed trees must
   equal the manifest exactly), then, with `lab_selfservice_manage_fapolicyd`, the fapolicyd
   restriction of participants (see Inputs). With the switch off, it removes this role's fapolicyd
   rules and trust file if they exist. For activation, it then runs `audit --deployment`. When
   `/var/lib/infralab-selfservice/restored-pending-audit` exists (a registry restore leaves it),
   the role first runs plain `lab-selfservice-admin audit`; if that fails, the play stops with
   admission closed and the message says to inspect the audit findings.
10. With `lab_selfservice_manage_network_guard` or `lab_selfservice_enabled`: runs
    `lab-selfservice-admin network apply` (only with `lab_selfservice_manage_network_guard`). It
    defines or updates the base filter `infralab-selfservice` and one owner filter
    `infralab-selfservice-u<uid>` per policy user, keeping their UUIDs, and removes the owner
    filter of a UID that left the policy. It refuses to remove such a filter while a domain refers
    to it. It also removes a leftover `/etc/infralab-selfservice/network-filter.xml`. It then runs
    `network check`, which fails when an installed filter is missing or differs from the policy.
11. The host egress filter of the participant UIDs (with `lab_selfservice_install`). It runs in
    step 6, right after the policy is installed and before the accounts task, inside the closed
    gate, so the table is loaded before any participant account can log in. The
    guest filters of step 10 do not see what a participant's own processes on the hypervisor send,
    so the role renders `/etc/infralab-selfservice/egress.nft` (root, 0600) from
    `lab_selfservice_policy` and loads it as the nftables table `inet infralab_selfservice_egress`
    through the unit `/etc/systemd/system/infralab-egress.service` (enabled and started,
    `WantedBy=sysinit.target`, ordered before `network-pre.target`, so it is in place at boot). The
    unit name does not start with `infralab-selfservice`, which keeps it outside the unit files
    `lab-selfservice-admin verify-install` attributes to the release.
    The file is checked with `nft -c -f` before it replaces the old one and starts with
    `delete table`, so a reload swaps the table atomically. For every policy user, enabled or not,
    connections to that user's own subnets and to `shared_destinations` are accepted first.
    Everything else of that user towards `networks[].subnet`, `protected_networks`,
    `protected_addresses`, multicast `224.0.0.0/4`, broadcast `255.255.255.255`, TCP ports 5700-65535 of
    `127.0.0.0/8` and `::1` (libvirt's default VNC ports run from 5900 and its websocket ports from
    5700, both up to 65535), and every IPv6 address other than `::1` is rejected (TCP with a reset, the rest
    with an ICMP admin-prohibited reply). Other destinations, loopback ports below 5700 and the
    internet stay open. The run repairs the table on every run: after the unit is enabled and
    started it reads `nft -j list table inet infralab_selfservice_egress` and runs
    `systemctl reload-or-restart` (skipped in `--check`) when the ruleset or the unit changed, the
    read fails (table absent) or it lacks a rule for some policy UID; an intact table reports no
    change, and a unit the run just started has loaded the file already. The role then reads
    the table again and fails unless the `output` chain has a rule for every policy UID, which keeps
    admission closed. firewalld does not touch this table.
    A participant can no longer reach the hypervisor's own addresses listed in
    `protected_addresses` or `protected_networks` (for example its uplink address) from the host
    shell or through an SSH forward; 127.0.0.1 below port 5700 stays reachable.
    Administrators and root are not matched (the rules are by UID). The table is static: it
    changes only when the role runs, so a changed policy needs a run, and a participant removed
    from the policy loses its rules at the next run. IPv6 other than `::1` is rejected for
    participants on the host. Check that the nameservers in `/etc/resolv.conf` are outside every protected
    network and every `networks[].subnet`, or participants lose DNS on the host; a nameserver listed
    in `shared_destinations` is open to participants' guests too.
12. Enables or disables the two timers (skipped in `--check` and whenever `lab_selfservice_install`
    is `false`, so a run that only disables self-service leaves the timers as they are). It reads
    the manifest of the release just installed and handles only a timer whose unit file
    `/etc/systemd/system/<unit>` that manifest lists; a stale unit file left by a rollback is not
    enabled or started.
13. Writes the receipt, then, with `lab_selfservice_enabled`, the admission marker and the open
    Polkit rule, last.

## What the role does not do

- It does not copy release files, create Python environments, or install launchers, the Polkit
  action or systemd units: the bundled installer does.
- It does not create bridges or storage and formats nothing. It creates accounts only with
  `lab_selfservice_manage_accounts`, and migrates the registry only through
  `lab-selfservice-admin migrate` (step 7).
- It installs no package except `fapolicyd`, and that only with `lab_selfservice_manage_fapolicyd`.
- It does not change sudoers, the firewalld configuration or any libvirt object other than the
  self-service network filters (the base filter and the owner filters). The host egress table
  (step 11) is a separate nftables table.

## Rollback

There is no downgrade to a release of format 1: the verifier refuses format 1 archives. To go back
to an earlier release, use a snapshot of the hypervisor, or run the role with the previous format 2
archive and its SHA256 (the previously installed release stays in `releases/`). An older service
refuses a registry of another schema, so restore the registry copy taken before the update
(a directory below `/var/backups/infralab-selfservice`, `lab-selfservice-admin restore --from <directory>`)
first.

## Administrative warnings

Prepare, before the first run: virtualization, networking and firewall; the participants' accounts
with stable UIDs matching the policy (or let the role create them with
`lab_selfservice_manage_accounts`); approved standalone images; bridges; and a dedicated mounted
filesystem at `/var/lib/libvirt/images/selfservice` (and at
`/var/lib/libvirt/images/selfservice-<class>` for every other storage class), each with capacity for
the full virtual disk budget of its class plus overhead. Use `virt_node` and `init`
administratively first; with `lab_selfservice_account_keys`, run `init` with `init_hardening` before
the first run of this role, because the keys are read from `/etc/ssh/authorized_keys.d/%u`. Participant accounts must not appear in `init_users`, and must not receive
`sudoers_rule` or privileged groups; `init` appends groups, so existing grants need explicit
removal by an administrator. Preserve the administrators' access.

Keep `firewalld_unmanaged_objects_clean: false` whenever self-service policy exists. Never remove
policy to bypass the cleanup guard. Preserve management and iDRAC rules.

A fresh installation starts with `lab_selfservice_enabled: false`. Review runtime, access, network
and storage evidence before enabling all confirmation and enforcement flags. Updates close
admission and drain running operations first. The private server lives in root-only
`/opt/infralab-selfservice`; the public client lives separately in `/opt/infralab-labctl` and runs
on the distribution Python.

Disable without deleting resources: set `lab_selfservice_enabled: false`,
`lab_selfservice_install: false` and `lab_selfservice_manage_network_guard: false`. Registry,
ownership, disks and forwards are retained. A reinstall of the OS without its registry backup does
not adopt existing VMs.
