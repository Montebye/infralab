## sadyr0012.infralab
This is the repository of the Ansible collection `sadyr0012.infralab`. It contains roles that deploy and manage the objects of a home lab. The playbooks that call them live in the control repository.

## Maintained roles

- `lab_selfservice`: installs and configures the self-service release (installer contract 2), with backup timers and a pre-update registry backup.
- `vms`: administrative creation and deletion of libvirt VMs; refuses the self-service name space.
- `virt_node`: prepares a virtualization node (packages, libvirt daemon mode, guest shutdown, journal, optional pool and images).
- `virt_network`: NetworkManager bridges for VMs, forwarding between firewalld zones.
- `firewalld`: manages firewalld objects; the cleanup of unmanaged objects runs inside self-service maintenance.
- `init`: base host setup and users.

`ansible-lint` covers `lab_selfservice`, `vms`, `virt_node` and, of `firewalld`, `tasks/unmanaged_objects.yml` and
`tasks/services_absent.yml` (`.ansible-lint`). The other roles, `init` and `virt_network` included, predate that
configuration and are not linted. The changes of each release are in `CHANGELOG.md`.
