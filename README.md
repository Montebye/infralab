## sadyr0012.infralab
It is repository for ansible collection sadyr0012.infralab. Collection contain roles and playbooks for deploy and manage home lab infrastructure objects. 

## Maintained roles

- `lab_selfservice`: installs and configures the self-service release (installer contract 2), with backup timers and a pre-update registry backup.
- `vms`: administrative creation and deletion of libvirt VMs; refuses the self-service name space.
- `virt_node`: prepares a virtualization node (packages, libvirt daemon mode, guest shutdown, journal, optional pool and images).
- `firewalld`: manages firewalld objects; the cleanup of unmanaged objects runs inside self-service maintenance.
- `init`: base host setup and users.

Other roles under `roles/` are legacy and are not linted. The changes of each release are in `CHANGELOG.md`.
