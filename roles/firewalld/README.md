# firewalld

Manages firewalld packages, the service, rich rules, services, ports and protocols, and reports
(or, on request, removes) objects the role does not manage.

| Variable | Default | Meaning |
| --- | --- | --- |
| `firewalld` | `{}` | `state`, `enabled` and `masked` of the `firewalld` unit; nothing is managed while it is empty. |
| `firewalld_package_state` | `present` | State of the firewalld package. |
| `firewalld_services` | `[]` | Services to enable: `name`, `zone`, optional `permanent`, `offline`, `immediate`. |
| `firewalld_ports` | `[]` | Ports to open: `port` (for example `80/tcp`), `zone`, optional `permanent`, `offline`, `immediate`. |
| `firewalld_protocols` | `[]` | Protocols to enable: `name`, `zone`. |
| `firewalld_rich_rules` | `[]` | Rich rules: `rule`, `zone`, optional `permanent`, `offline`, `immediate`. |
| `firewalld_services_absent` | `[]` | `{name, zone}` services to remove, each in runtime and permanent configuration. `ssh` is refused, and so is a service that is also in `firewalld_services`. |
| `firewalld_unmanaged_objects_clean` | `false` | Cleanup of unmanaged objects (below). |
| `firewalld_selfservice_admin` | `/usr/local/sbin/lab-selfservice-admin` | Self-service administrator command used by the cleanup. |
| `firewalld_sshd_binary` | `/usr/sbin/sshd` | Binary that runs `sshd -T` for the cleanup guard. |
| `firewalld_cmd_binary` | `/usr/bin/firewall-cmd` | Binary that reads service ports for the cleanup guard. |
| `firewalld_ssh_ports` | `[]` | Extra SSH ports the cleanup guard protects. |

Use `firewalld_services_absent` for installer defaults nobody runs (on Rocky Linux 9: `cockpit` in
`public`; `cockpit`, `mdns`, `samba-client` in `internal`) only after you have checked on the host
that they are unused.

## Cleanup of unmanaged objects

The unmanaged-object step runs only when `firewalld.state` is `started`.
`firewalld_unmanaged_objects_clean` (default `false`) lets the run disable rich rules, services,
ports and protocols that exist in the active zones but are not listed in the role variables. With
the default the run only prints them.

Rules registered by the self-service executor are not listed anywhere in the role variables, so a
cleanup would remove them. When `firewalld_selfservice_admin` (default
`/usr/local/sbin/lab-selfservice-admin`) exists, `tasks/unmanaged_objects.yml` therefore:

1. reads `status` and refuses to run when self-service maintenance is already active, so it never
   ends an administrator's own window (only when the cleanup is enabled);
2. begins exclusive maintenance with `maintenance begin --exclusive` (new requests are refused and
   operations in flight finish first), only when the cleanup is enabled;
3. runs `export-firewall` and, when the cleanup is enabled, stops unless it completed, because
   service-owned rules could not be told apart;
4. treats the exported rules as managed, so the cleanup never removes them;
5. ends the maintenance it began with `maintenance end --reason`, also when the cleanup failed.

Before any of this, and before the maintenance window opens, a cleanup reads `sshd -T`
(`firewalld_sshd_binary`, default `/usr/sbin/sshd`; fails closed if `sshd -T` fails), combines port
22 with every port declared by `sshd -T` (`port` lines and the port of `listenaddress host:port`
lines), `ansible_port`, `firewalld_ssh_ports` (default `[]`) or
`init_hardening_sshd_settings.Port`, and refuses when the cleanup would remove any of:
- the `ssh` service from an active zone without a matching `{name: ssh, zone: <zone>}` in
  `firewalld_services`;
- another service whose TCP ports cover a protected SSH port (`ssh-mgmt` with `2222/tcp`), read
  with `firewall-cmd --permanent --service=<name> --get-ports` (`firewalld_cmd_binary`, default
  `/usr/bin/firewall-cmd`; read-only, and a service that cannot be read stops the cleanup);
- a TCP port or port range covering a protected SSH port without a matching entry in
  `firewalld_ports`;
- a rich rule naming `service name="ssh"` or a TCP port/forward-port entry for a protected SSH
  port, or an accept rich rule without any service, port, protocol, ICMP, forward-port,
  source-port or masquerade element (it admits every port of its source), without a matching entry
  in `firewalld_rich_rules`.

Not covered: an accept rich rule limited only by `protocol value="tcp"` or by `source-port`; the
guard lets the cleanup remove those.

The message names the protected ports and offending objects. Declare them for each active zone first.
Nothing is changed when the guard refuses.

An interrupted cleanup (a lost SSH connection, Ctrl-C) leaves its maintenance marker, and
participants stay blocked. The next cleanup refuses to run while the marker exists. After checking
that no cleanup is running, end it with
`lab-selfservice-admin maintenance end --reason "firewalld cleanup"`.

Without the command the maintenance, export and exclusion steps are skipped, because no self-service is
installed whose rules need protecting; the SSH guard still runs. Keep
`firewalld_unmanaged_objects_clean: false` whenever self-service policy exists; preserve management
and iDRAC rules. The control playbooks `hypervisor.yml` and `virt_node.yml` refuse a true value.
