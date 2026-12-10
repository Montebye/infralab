# lab_selfservice

Administrative deployment role for Rocky Linux 9 with SELinux enforcing. It installs an
administrator-supplied self-service release of release format 2 through the installer that the
release itself carries (installer contract 2), then configures the host around it. The role holds
no payload file names, versions or launchers, except the release version read of step 3 and the
public client paths the fapolicyd tasks name (`/usr/local/bin/labctl` and the `/opt/infralab-labctl/`
and `/usr/local/bin/` prefixes they select from the installed manifest): everything installed below
`/opt`, `/usr/local` and `/usr/share/polkit-1/actions` comes from the archive.

## Inputs

- `lab_selfservice_release_archive`: absolute controller path of the reviewed archive. Only the
  content counts: the path is excluded from the deployment digest. The archive must be a release
  of 0.5 or later: the role enables the backup and audit timers that 0.5 ships (a 0.4 archive works
  only with `lab_selfservice_backup_timer` and `lab_selfservice_audit_timer` both `false`), and it
  requires policy schema 2, which releases before 0.4 refuse. An installed 0.2.0 is upgraded
  (step 3).
- `lab_selfservice_release_sha256`: SHA256 of that archive. It identifies the release; a version
  number does not.
- `lab_selfservice_policy`: the complete administrative policy, installed as
  `/etc/infralab-selfservice/policy.json` (0600). From release 0.4 it is policy schema 2
  (`schema_version: 2`): every `images` entry carries `sha256`, the reviewed SHA256 of the image
  (64 lowercase hexadecimal characters), and `shared_destinations` lists the networks every
  participant may reach (`[]` for none). Release 0.4 refuses schema 1 and earlier releases
  refuse schema 2, so the policy and the release change together.
- `lab_selfservice_settings`: optional service settings, default `{}`, every value an integer
  (table below). The role refuses any other key, value or type before it changes anything,
  admission included (step 1), adds `schema_version: 1` (do not set it yourself) and installs
  `/etc/infralab-selfservice/settings.json` (0600), which `lab-selfservice-admin` reads for every
  command. The three `participant_*` values also set the participant slice limits.
- `lab_selfservice_storage_classes` (default `[ssd]`) and `lab_selfservice_default_storage_class`
  (default `ssd`): the storage classes of the disk pools, 1 to 8 unique names matching
  `^[a-z][a-z0-9]{0,15}$`, and the default among them. They are written to `settings.json` as
  `storage_classes` and `default_storage_class` (do not put them in `lab_selfservice_settings`,
  which takes integers only). The default class owns `/var/lib/libvirt/images/selfservice`, every
  other class owns `/var/lib/libvirt/images/selfservice-<class>`. Each root must be a mounted
  dedicated filesystem (`virt_node_selfservice_pools`; its default pool must equal the default
  class). Both variables are deployment intent: changing them closes admission for that run. Do
  not change the default class once VMs exist; the service refuses VM rows whose class has no
  root. `disk_gib` in the policy is a map class to GiB from policy schema 3 and `policy check`
  validates it against these classes.
- `lab_selfservice_required_protected_ports`: ports the policy's `protected_ports` must
  contain, default `[]`; integers. The service no longer requires particular ports itself.
- `lab_selfservice_required_protected_networks`: networks the policy's `protected_networks` must
  list, default `[]`. The check is exact membership of the string: write each entry in
  canonical form (`192.168.0.0/24`) exactly as the policy lists it. A broader protected network
  that contains an entry does not satisfy it, so a policy that protects `192.168.0.0/16` must
  also list `192.168.0.0/24` when that is required.
- Flags (`defaults/main.yml`): `lab_selfservice_install` defaults to `true`; activation and
  management default to `false`: `lab_selfservice_enabled`, `lab_selfservice_manage_enforcement`,
  `lab_selfservice_manage_network_guard`, `lab_selfservice_manage_accounts`,
  `lab_selfservice_manage_fapolicyd`, `lab_selfservice_disk_budget_confirmed`,
  `lab_selfservice_management_protection_confirmed`, `lab_selfservice_access_audit_confirmed`.
  Each must be a real boolean: the first task refuses a string, number or null before anything
  else, so pass `-e '{"lab_selfservice_enabled": false}'` or a vars file, not `-e name=false`.
- `lab_selfservice_backup_timer` and `lab_selfservice_audit_timer` (default `true`, real booleans,
  part of the deployment intent): enable and start, or disable and stop,
  `infralab-selfservice-backup.timer` (03:15, `lab-selfservice-admin backup`) and
  `infralab-selfservice-audit.timer` (04:15, plain `lab-selfservice-admin audit`, the drift
  audit; exit 3 marks the unit failed). Both add up to 900 s of random delay. The role itself never
  runs the drift audit: `audit --deployment` keeps its meaning of runtime and access checks.
- `lab_selfservice_manage_accounts` (default `false`): when `true`, the role creates or completes
  the policy users after it installs the checked policy and before it sets the group membership
  (`tasks/accounts.yml`). A policy username listed in `lab_selfservice_protected_accounts`
  (default `[]`; the test profile lists `akuznetsov`, `cloudlab`, `root`) is refused before any
  change whether or not `lab_selfservice_manage_accounts` is `true`; with account management on,
  the role also refuses a key owner that is not a policy username, a UID outside 1000–59999 and a
  key that is not one plain public key line (no options, no newline). An existing account must
  already have the policy UID; the role never changes a UID and never removes an account. Before
  it changes any account it runs `lab-selfservice-admin account-check` for every existing policy
  account, so an account in a privileged group stops the run instead of losing its groups. Each
  user gets shell `/bin/bash`, a home directory and, with `append: false`, both `lab-selfservice`
  and `lab-selfservice-accounts` when `enabled`, or `lab-selfservice-accounts` alone otherwise, so
  disabling a user in the policy revokes admission without lifting fapolicyd or Polkit denies.
  Removing a user from the policy instead takes it out of both groups: the denies are lifted while
  its shell and keys stay. Retire a participant with `enabled: false`; to stop a disabled
  account from running anything, expire it (`chage -E 0`) and end its sessions
  (`loginctl terminate-user`).
- `lab_selfservice_manage_fapolicyd` (default `false`; `tasks/fapolicyd.yml`): when `true`,
  members of the participant restriction group `lab-selfservice-accounts` (every policy user,
  enabled or disabled) and of the admission group `lab-selfservice` cannot run their own files
  (`./x`, `ld.so ./x`, untrusted shared libraries) and cannot hand script files of the recognised
  language types to an interpreter (`python3 x.py`, `bash x.sh`, `perl x.pl`). This raises the
  bar; it is not a boundary: arbitrary code stays reachable through trusted interpreters, and the
  boundary remains the executor's checks (`docs/security.md` of the service, invariants 1-11). The
  role installs the `fapolicyd` package, sets `permissive = 0` and `trust = rpmdb,file` in
  `fapolicyd.conf`, removes the package's default rules (they deny untrusted programs to every
  account, Ansible's modules included) except `10-languages.rules`, and writes
  `rules.d/50-infralab-selfservice.rules`: every deny is written once for the GID of
  `lab-selfservice-accounts` and once for the GID of `lab-selfservice` (supplementary membership
  counts), the last rule allows everything else. The admission group is named too because a
  process keeps the groups of its login: a session opened before a host moved to the two-group
  model holds only `lab-selfservice` until it ends. The Polkit deny block names both groups for the
  same reason. Only processes that hold one of the groups are restricted: root, administrators,
  libvirt and QEMU and the executor behind `pkexec` are not. Ansible tasks that run as a
  participant (`become_user`, the key tasks below) are restricted too, so they run pipelined
  (`ansible_pipelining: true`) with `PYTHONNOUSERSITE=1` and a 60 s timeout: the module reaches the
  interpreter on stdin instead of as a file the participant's interpreter would be refused. The rules are parsed
  together with `10-languages.rules` before they are installed, and `fagenrules` keeps the previous
  `compiled.rules` when the merged set fails. The trust file `trust.d/infralab-selfservice` lists
  the public client of the installed release (`/opt/infralab-labctl/**`, `/usr/local/bin/*` from
  the manifest, measured on the host) and is rewritten on every run, so an upgrade replaces it. A
  changed configuration, rule set or trust file reloads fapolicyd with SIGHUP (fapolicyd 2.0:
  configuration, rules and trust database are reloaded without dropping its fanotify marks, so
  there is no window without enforcement); the run then waits up to 60 seconds until
  `fapolicyd-cli --check-status` reports a new config, ruleset and trust database generation. A
  reload that a failed or interrupted run did not finish is kept as the root-only marker
  `/var/lib/infralab-selfservice/fapolicyd-reload-pending` (0600): it is written as soon as the
  configuration, rules or trust file changed, removed only after the generations check passed, and
  the next run reloads while it exists even when nothing changed. A daemon that was not running is
  started fresh, loads everything and is not reloaded (a running one that only gets enabled is).
  Before installing or modifying fapolicyd, the run refuses either group with GID 0, one that holds
  the connecting account or any protected account, any member of either group (supplementary or
  primary GID) that `lab-selfservice-admin account-check` refuses, a `fapolicyd.rules` file and any
  rule file that is neither the package's nor the role's. Last, `nobody` holding one of the two
  groups as a supplementary group, once per group, must run `labctl --help` and must be refused
  (EPERM) `ld.so /usr/bin/true`, a shell script and a Python script, each probe under `timeout`
  and a task timeout; the probe scripts are removed. Denials are logged by fapolicyd (`journalctl -u fapolicyd`). Skipped in
  `--check`.
  - Not closed: code given to an interpreter on its command line or stdin (`python3 -c`,
    `bash -c`, `bash < file`); text without a shebang that fapolicyd types as `text/plain`
    (`bash file`); native code that a trusted interpreter writes to memory and executes
    (`memfd_create` and `execve` of `/proc/self/fd/N` from `python3 -c`; the memfd mount is not
    watched); input types outside `%languages`, such as a zip archive (`python3 app.zip`,
    typed `application/zip` or `application/octet-stream`). Denying zip archives to participants
    is not possible: the pipelined key tasks run Ansible's module payload as a zip file in the
    participant's temporary directory (proved on the test stand); a ftype deny would also miss
    zips the type detection calls `application/octet-stream`. Files in a tmpfs mounted inside a
    user and mount namespace (`unshare -Urm`) are not watched by fapolicyd and are not `noexec`;
    `init_hardening_disable_user_namespaces: true` (role `init`) closes this.
  - fapolicyd fails open: `systemctl stop fapolicyd` lifts the restriction at once, and the next
    run with the switch on starts it again; `permissive = 1` only logs until the next run. With
    the switch `false` and this role's rules or trust file present (it managed fapolicyd before),
    the run stops and disables fapolicyd and removes those two files; the package, its
    configuration and the removed package rules stay as they are (put rules in `rules.d` before
    starting fapolicyd again). Without them it changes nothing.
- `lab_selfservice_account_keys` (default `{}`): map of policy username to a list of SSH public
  key lines. The role creates `~/.ssh` (0700) and adds each line to `~/.ssh/authorized_keys`
  (0600) with `lineinfile`, both as the account itself (`become_user`, pipelined,
  `PYTHONNOUSERSITE=1`, 60 s timeout), never as root, because the account controls its home; other
  keys in the file stay. Removing a key from the map does not remove it from the host. In check mode
  the home directories do not exist yet, so keys are skipped.
  - What this prevents and what it does not: the results are not registered, but the
    `ansible_facts` a module returns become host facts all the same, and host facts outrank
    inventory variables for the rest of the run. Before any account change the run therefore
    requires `kernel.yama.ptrace_scope` 1 or more (read from `/proc/sys/kernel/yama/ptrace_scope`;
    role `init` sets 1 with `init_hardening` and `init_hardening_sysctl`), so that no other
    process of the participant can attach to the module (ptrace, `/proc/<pid>/mem`), and
    `PYTHONNOUSERSITE=1` keeps the participant's `.pth` files out. Not prevented: the module
    writes its payload zip to the system temporary directory as the participant before it
    imports it, so a process of the participant could replace that file and forge facts (a
    hypothesis, not tried); installing the keys root-side, outside the home, would close it. The
    participant can also make a key task fail or stall (a read-only `~/.ssh`, a directory named
    `authorized_keys`), which fails the run inside the fail-closed block and so closes admission;
    the loop label names the account.

| Key | Default | Range | Used from |
| --- | --- | --- | --- |
| `command_timeout_seconds` | 120 | 10-3600 | 0.2 |
| `provision_timeout_seconds` | 900 | 60-7200 | 0.2 |
| `stop_timeout_seconds` | 90 | 10-900 | 0.2 |
| `guest_agent_timeout_seconds` | 15 | 10-900 | 0.9 |
| `participant_cpu_quota_percent` | 100 | 10-6400 | 0.2 |
| `participant_memory_max_mib` | 512 | 128-1048576 | 0.2 |
| `participant_tasks_max` | 128 | 16-65536 | 0.2 |
| `lock_wait_seconds` | 120 | 1-3600 | 0.3 |
| `operation_retention_days` | 180 | 1-3650 | 0.3 |
| `orphan_pending_hours` | 24 | 1-8760 | 0.3 |
| `rate_limit_per_hour` | 240 | 10-100000 | 0.3 |
| `console_tail_bytes` | 65536 | 1024-1048576 | 0.6 |
| `backup_keep` | 14 | 1-365 | 0.5 |

From 0.3, `lock_wait_seconds` bounds how long a participant request waits for the registry
lock; `operation_retention_days` is the age after which failed operations that reserved nothing
and the command and crash logs are pruned; `orphan_pending_hours` the age after which a pending
operation that reserved nothing is closed; `rate_limit_per_hour` the number of new operations
one account may start per hour (a replay of an existing operation is not counted). Keys of a
later release are accepted and have no effect yet.

These variables are the only inputs. Every other variable the role uses is internal and named
`_lab_*`; extra vars outside the documented inputs are unsupported, because Ansible ranks extra
vars above every variable the role sets. A variable with the `lab_selfservice_` prefix that is
not listed here is ignored, by the deployment digest too.

Variables may be templates; the deployment digest is computed from their resolved values. A
setting's value must still render as an integer: a literal integer, a bare reference to an
integer variable such as `"{{ keep }}"` and a reference to a whole settings mapping are
accepted, while a filter expression such as `"{{ keep | int }}"` renders a string and is refused.

No input is a secret, and the role uses no `no_log`. Keep credentials out of these variables.

## What the role does, in order

1. Refuses any flag that is not a real boolean. Requires Rocky 9, enforcing SELinux and, for
   activation, the install, confirmation and enforcement flags. When installing, it then
   checks the inputs before it changes anything, admission included: absolute archive path,
   SHA256, policy users with plain lowercase usernames, integer UIDs (they become command
   arguments) and a real boolean `enabled`, settings (keys and ranges above, no
   `schema_version`), a valid `sha256` in every policy image, lists for the two
   `lab_selfservice_required_protected_*` inputs and the policy's `protected_ports` and
   `protected_networks`, every `lab_selfservice_required_protected_ports` entry in the policy's
   `protected_ports` and every `lab_selfservice_required_protected_networks` entry, as the exact
   string, in its `protected_networks`.
2. Computes the deployment digest over the resolved values of the inputs above except the
   archive path. When nothing changed and self-service stays enabled, it runs
   `lab-selfservice-admin verify-install` and, when that passes, `audit --deployment`. When the
   digest differs from `/etc/infralab-selfservice/deployment-receipt`, self-service is
   disabled, the administrator command is missing, `verify-install` does not pass (any non-zero
   exit, a missing subcommand included) or the audit fails, it removes the admission marker and
   closes the Polkit gate first, so the installer never replaces files while participants are
   admitted. A failed audit (a hand-broken `policy.json` fails it too) then stops the play with
   admission closed; fix the cause and run the role again. A failed `verify-install` instead
   lets the run repair the installation. A changed digest also removes the receipt before the
   first change, so after a failed run that changed the intent the next run takes this closed
   path again; a failed run of an unchanged deployment, its audit included, keeps the receipt.
   Every step after this decision (steps 3–11: drain through timers) runs inside a fail-closed
   block: any failure removes the admission marker, writes the closed Polkit rule, keeps the
   receipt as it is, and re-raises. The two closing steps are independent: the closed rule is
   written even when the marker removal fails, and the play still fails. A host that becomes
   unreachable inside the block is not rescued, so neither closing step runs: admission stays as
   step 2 left it (closed when the intent changed or the audit failed, open otherwise) until the
   next run.
3. Runs `lab-selfservice-admin check --wait 300` when the administrator command exists. It waits
   at most 300 s for the registry lock, so running operations finish before anything changes;
   any failure stops the play. The installed release decides the command: `--wait` arrived in
   0.3, so when `service_version` in `/opt/infralab-selfservice/release-manifest.json` is older
   (v0.2.0), or a contract 1 installation has no such manifest, the role runs plain `check`,
   which waits without a bound. A manifest that cannot be read or names no `X.Y.Z` version stops
   the play. That path is the one payload file name the role knows; the read goes once no host
   runs a release before 0.3.
   It also creates the backup directory `/var/backups/infralab-selfservice` (root, 0700) used by the
   backup command and the timer. `/var/backups` is created (root, 0755) only when it is absent; an
   existing one keeps its owner and mode.
   On a changed deployment, once the drain passed and nothing has changed yet, it runs
   `lab-selfservice-admin backup` when the registry exists and the installed release is 0.5 or
   later (older administrator commands have no `backup`, so the first upgrade to 0.5 takes no
   automatic copy: copy the registry by hand first). It sits after the receipt removal and the
   closed gate, so no participant request changes the registry meanwhile, and before the
   installer swaps trees or migrates. An unchanged run takes no backup (it keeps `changed=0`),
   and neither does `--check`. A failed backup stops the play with admission closed.
4. Preflight: required RPMs, the mounted pool `/var/lib/libvirt/images/selfservice` and the mounted
   pool `/var/lib/libvirt/images/selfservice-<class>` of every other storage class, each policy
   image file matching its `sha256`, an executable `/usr/bin/genisoimage` and real Linux bridges
   for every policy network.
5. Install:
   - creates `/var/lib/infralab-selfservice` (0700), `/etc/infralab-selfservice` (0755), the pool
     directory and the pool directory of every other storage class (0711) and
     `/var/lib/infralab-selfservice/releases` (0700); a symbolic link or a
     file in place of any of them stops the play;
   - checks the release record `releases/installed` before anything is copied;
   - copies `files/verify-release.py` to `/var/lib/infralab-selfservice/verify-release.py` and the
     archive to `releases/<sha256>.tar.gz` (both 0600), and verifies the SHA256, the format and
     every member before extraction;
   - extracts into a fresh `releases/<sha256>/`; an earlier extraction is always discarded;
   - runs `/usr/bin/python3 -IB releases/<sha256>/installer/install.py apply --staging
     releases/<sha256>` as root. The installer takes the registry lock (at most 120 s), swaps the
     trees, writes the single files, removes what the release no longer contains, restores the
     SELinux labels of what it installed and proves the result against the manifest. Its
     `changed` decides whether the task changed. Its file lists, thousands of lines on the first
     upgrade, are not printed at the default verbosity;
   - records the installed and the previously installed SHA256 in `releases/installed` and
     removes every other entry directly below `releases/`; links are removed, never followed;
   - reloads systemd (`daemon_reload`) whenever the installer reported a change, so units of the
     release such as `infralab-selfservice.slice` are loaded before admission can reopen;
   - restores the label of each pool directory itself, never recursively: libvirt owns the labels
     of guest disks.
6. Installs `settings.json`, then the policy through the template's `validate:`, which runs
   `lab-selfservice-admin policy check` on the candidate: a policy the service refuses is never
   installed, and the play stops before any account or group change. A `--check` run does not
   validate. With `lab_selfservice_manage_accounts` it then runs `lab-selfservice-admin
   account-check USER UID` for every existing policy account, creates the groups
   `lab-selfservice` and `lab-selfservice-accounts` and the policy accounts and installs their
   keys (see Inputs). Next, `policy.yml` creates both groups (whether or not account management is
   on), verifies bound UIDs, runs `lab-selfservice-admin account-check USER UID` for every policy
   user regardless of `lab_selfservice_manage_enforcement`, and sets the exact membership of
   `lab-selfservice` (enabled users) and `lab-selfservice-accounts` (all policy users, enabled or
   disabled).
7. Runs `lab-selfservice-admin migrate` on every installing run. It brings the registry to the
   schema of the installed release, with a backup, and reports a change only when a step ran;
   at the current schema it changes nothing. Every other command that opens the registry
   refuses an older schema, and `migrate` needs the installed policy, so it runs here, before
   any of them. On a changed run admission is closed at that point, and a failing `migrate`
   leaves it closed. The next run then stops at its first `check`, which refuses the older
   schema: fix the cause, run `/usr/local/sbin/lab-selfservice-admin migrate` as root (it backs
   up the registry first) and run the role again. A failure after the installer has swapped the
   trees and before `migrate` (the rest of step 5, or step 6: the settings and the policy) needs
   the same manual `migrate`, because the next run's drain refuses the old schema. `policy check`
   refuses an older registry schema too, so a policy change in the same run as a registry schema
   upgrade stops in step 6 and needs that manual `migrate`. That recovery works only when the
   installed policy is one the new release accepts: install 0.4 over 0.3 (registry schema 4 on
   both sides), never directly over 0.2, whose schema 1 policy 0.4 refuses.
8. Enforcement: refuses privileged accounts through
   `lab-selfservice-admin account-check USER UID` before any restriction, then writes the
   participant slice drop-ins (`CPUQuota`, `MemoryMax`, `MemorySwapMax=0`, `TasksMax`) and the
   KVM udev rule and restricts `/dev/kvm`.
9. Runs `lab-selfservice-admin check --wait 300`, then `verify-install` (the installed trees must
   equal the manifest exactly), then, with `lab_selfservice_manage_fapolicyd`, the fapolicyd
   restriction of participants (see Inputs), then, for activation, `audit --deployment`.
10. With `lab_selfservice_manage_network_guard`, runs `lab-selfservice-admin network apply`: it
    defines or updates the base filter `infralab-selfservice` and one owner filter
    `infralab-selfservice-u<uid>` per policy user, keeping their UUIDs, removes the owner filter
    of a UID that left the policy once no domain refers to it, and removes the
    `/etc/infralab-selfservice/network-filter.xml` of earlier releases. It then always runs
    `network check`, which fails when an installed filter is missing or differs from the policy.
11. Enables or disables the two timers (`systemd_service`; skipped in `--check` and whenever
    `lab_selfservice_install` is `false`, so a run that only disables self-service leaves the timers
    as they are).
12. Writes the receipt, then the admission marker and the open Polkit rule, last.

## What the role does not do

- It does not copy release files, create Python environments, or install launchers, the Polkit
  action or systemd units: the bundled installer does.
- It does not create accounts, bridges or storage or format anything. It migrates the registry
  only through `lab-selfservice-admin migrate` (step 7).
- It installs no package except `fapolicyd`, and that only with `lab_selfservice_manage_fapolicyd`.
- It does not change sudoers, the firewalld configuration or any libvirt object other than the
  self-service network filters (the base filter and the owner filters).

## Upgrade from installer contract 1

The first run with a format 2 release changes the digest, so admission closes before the
installer runs. The installer replaces both trees: the private and public virtual environments,
the bundled collection, the runner and the other contract 1 files disappear, and so do
`ansible-tmp`, `ansible-remote` and an empty `jobs` below `/var/lib/infralab-selfservice`. A
`jobs` directory that is not empty stops the installer before any change; finish those jobs first.
After the first successful run, retention removes the contract 1 `releases/release.tar.gz` and its
extracted directory. A `wheels` directory left in `/var/lib/infralab-selfservice` by an offline
kit is not touched; remove it administratively when nothing needs it.

There is no downgrade to a release of format 1 through this role: the verifier refuses format 1
archives. Roll back with a snapshot, or with the previous format 2 archive and its SHA256 (the
previously installed one stays in `releases/`) when that release is 0.5 or later; a rollback to
0.4 needs both timer flags `false` first, because 0.4 has no `backup` and no plain `audit`. This
role cannot install a release before 0.4: it requires policy schema 2, which those releases refuse.
Rolling back to 0.3 needs a snapshot, or the collection before policy schema 2 (commit b118a3b)
with the schema 1 policy and `lab_selfservice_image_sha256`. The latter works only before any
profile 2 VM exists: 0.3 does not verify profile 2 VMs.

## Administrative warnings

Prepare virtualization, networking, firewall, the participants' personal accounts with stable
UIDs matching the policy, approved standalone images, bridges and a dedicated mounted filesystem
at `/var/lib/libvirt/images/selfservice` (and one at `/var/lib/libvirt/images/selfservice-<class>`
for every other storage class), each with capacity for the full virtual disk budget of its class
plus overhead. Use `virt_node` and `init` administratively first. Participant `init_users` must omit
`sudoers_rule` and privileged groups; `init` appends groups, so existing grants need explicit
administrator removal. Preserve administrators' access.

Keep `firewalld_unmanaged_objects_clean: false` whenever self-service policy exists. Never remove
policy to bypass the cleanup guard. Preserve management and iDRAC rules.

A fresh installation starts with `lab_selfservice_enabled: false`. Review runtime, access, network
and storage evidence before enabling all confirmation and enforcement flags. Updates close
admission and drain running operations first. The private server lives in root-only
`/opt/infralab-selfservice`; the public client lives separately in `/opt/infralab-labctl` and runs
on the distribution Python. Previously obtained source copies cannot be revoked by permissions.

Disable without deleting resources: set `lab_selfservice_enabled: false`,
`lab_selfservice_install: false` and `lab_selfservice_manage_network_guard: false`. Registry,
ownership, disks and forwards are retained. Backup and restore must be consistent; reinstalling an
OS without its registry does not adopt existing VMs. Production execution and publication require
administrator authorization.
