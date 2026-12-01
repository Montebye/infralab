# virt_node

Prepares a virtualization node: packages, libvirt daemons, clean guest shutdown, sysctl, persistent
journal, and optionally the self-service pool filesystem and base images. Defaults change nothing
on a running host beyond the actions listed here.

In modular mode (detected with `auto`, or asked for) the role stops and disables the monolithic
units `libvirtd.service`, `libvirtd.socket`, `libvirtd-ro.socket` and `libvirtd-admin.socket`, and
enables and starts the sockets of `virt_node_modular_sockets`. The first run on a host where the
monolithic units are still enabled therefore changes them, even with `auto`.

## Variables

| Variable | Default | Meaning |
| --- | --- | --- |
| `virt_node_libvirt_mode` | `auto` | `auto` keeps the running mode; `modular` or `monolithic` asks for one. |
| `virt_node_libvirt_convert` | `false` | Must be `true` to apply a mode different from the running one. |
| `virt_node_modular_sockets` | ten `virt*d.socket` units | Enabled and started in modular mode. |
| `virt_node_guests_parallel_shutdown` | `10` | `PARALLEL_SHUTDOWN` of `libvirt-guests` (always managed). |
| `virt_node_guests_shutdown_timeout` | `300` | `SHUTDOWN_TIMEOUT` of `libvirt-guests`. |
| `virt_node_selfservice_pool` | `{}` | Exactly one of `device: /dev/...` or `file: {path, size_gib}` (test hosts only). Creates xfs (never forced) and mounts it at `/var/lib/libvirt/images/selfservice`. |
| `virt_node_images` | `[]` | Entries `{dest, src, sha256}`; `src` is an http(s) URL or a local path. Each image must be a standalone qcow2. |

Mode detection reads the active state of `virtqemud.socket`/`virtqemud.service` and
`libvirtd.socket`/`libvirtd.service`. `auto` fails when both or neither mode is active.
