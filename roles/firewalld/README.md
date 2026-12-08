# firewalld

Manages firewalld packages, the service, rich rules, services, ports and protocols, and reports
(or, on request, removes) objects the role does not manage.

`firewalld_ports` are applied whenever the list is non-empty (they used to need a non-empty
`firewalld_services`). `firewalld_services_absent` (default `[]`) lists `{name, zone}` services to
remove, each in runtime and permanent configuration; `ssh` is refused. Use it for installer
defaults nobody runs (on Rocky Linux 9: `cockpit` in `public`; `cockpit`, `mdns`, `samba-client` in
`internal`) only after the host survey shows they are unused.

## Cleanup of unmanaged objects

`firewalld_unmanaged_objects_clean` (default `false`) lets the run disable rich rules, services,
ports and protocols that exist in firewalld but are not listed in the role variables. With the
default the run only prints them.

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

Before any of this, and before the maintenance window opens, a cleanup is refused when it would
remove the `ssh` service from an active zone: `ssh` is in the zone and `firewalld_services` has no
`{name: ssh, zone: <zone>}` entry for it. The message names the zones. Declare `ssh` per zone
first; production's zones come from the host survey. Nothing is changed when the guard refuses.

An interrupted cleanup (a lost SSH connection, Ctrl-C) leaves its maintenance marker, and
participants stay blocked. The next cleanup refuses to run while the marker exists. After checking
that no cleanup is running, end it with
`lab-selfservice-admin maintenance end --reason "firewalld cleanup"`.

Without the command nothing of this runs and the cleanup behaves as before. Keep
`firewalld_unmanaged_objects_clean: false` whenever self-service policy exists unless the cleanup
has been reviewed; preserve management and iDRAC rules.
