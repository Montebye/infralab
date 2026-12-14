# virt_node

Prepares a virtualization node: packages, libvirt daemons, clean guest shutdown, IPv4 forwarding
(`net.ipv4.ip_forward = 1` in `/etc/sysctl.d/virt.conf`), a persistent journal
(`/etc/systemd/journald.conf.d/60-infralab-persistent.conf`), and optionally the self-service pool
filesystems and base images. Defaults change nothing on a running host beyond the actions listed
here.

In modular mode (detected with `auto`, or asked for) the role stops and disables the monolithic
units `libvirtd.service`, `libvirtd.socket`, `libvirtd-ro.socket` and `libvirtd-admin.socket`, and
enables and starts the sockets of `virt_node_modular_sockets`. The first run on a host where the
monolithic units are still enabled therefore changes them, even with `auto`. In monolithic mode the
role stops and disables the modular daemons (`virtlogd` and `virtlockd` stay, `libvirtd` uses them
too) and starts `libvirtd`.

## Variables

| Variable | Default | Meaning |
| --- | --- | --- |
| `virt_node_libvirt_mode` | `auto` | `auto` keeps the running mode; `modular` or `monolithic` asks for one. |
| `virt_node_libvirt_convert` | `false` | Must be `true` to apply a mode different from the running one. |
| `virt_node_modular_sockets` | ten `virt*d.socket` units | Enabled and started in modular mode. |
| `virt_node_guests_parallel_shutdown` | `10` | `PARALLEL_SHUTDOWN` of `libvirt-guests`. The role always writes `/etc/sysconfig/libvirt-guests` with `ON_BOOT=ignore` and `ON_SHUTDOWN=shutdown`, and enables the service. |
| `virt_node_guests_shutdown_timeout` | `300` | `SHUTDOWN_TIMEOUT` of `libvirt-guests`. |
| `virt_node_selfservice_pools` | `{}` | Storage class (`^[a-z][a-z0-9]{0,15}$`, 1 to 8) mapped to exactly one of `device: /dev/mapper/...`, `/dev/disk/by-id/...` or `/dev/disk/by-uuid/...` (anything else is refused, and so is a device already mounted outside its pool root) or `file: {path, size_gib}` (a loop-mounted backing file, meant for test hosts). No device or file may serve two classes. Each pool gets an xfs filesystem (never forced) mounted on its class root. The old single-pool variable `virt_node_selfservice_pool` is refused. |
| `virt_node_selfservice_default_pool` | `''` | The class that owns `/var/lib/libvirt/images/selfservice`; required (and must be a key of the pools) when pools are given. Every other class is mounted at `/var/lib/libvirt/images/selfservice-<class>`. It must equal `lab_selfservice_default_storage_class`. |
| `virt_node_images` | `[]` | Entries `{dest, src, sha256}` and optional `from_controller` (default `false`); `src` is an http(s) URL, an absolute path on the host, or with `from_controller: true` an absolute path on the Ansible controller (hashed there before it is sent). The parent directory of `dest` is created (root, 0711, like libvirt's own image directory) and relabelled. Each image must be a standalone qcow2. |

Mode detection reads the active state of `virtqemud.socket`/`virtqemud.service` and
`libvirtd.socket`/`libvirtd.service`. When neither mode is active (a freshly installed libvirt,
whose presets enable units but start nothing) it reads which of these units are enabled and takes
that mode when exactly one mode is enabled. `auto` fails when both modes are active, or when
neither is active and not exactly one is enabled.

`virt_node_packages` defaults to everything later roles and the self-service need on a minimal
Rocky Linux 9: `libvirt qemu-kvm virt-install xorriso python3-libvirt python3-lxml python3-pyyaml
polkit acl tar` (`xorriso` provides `/usr/bin/genisoimage`; `tar` unpacks the self-service
release).

A pool `device` may be a symlink such as `/dev/mapper/<vg>-<lv>` or `/dev/disk/by-id/...`; the
role follows it and requires a block device. When the pool root is already a mountpoint, its
mounted source must resolve to the same block device (same major:minor) as the configured `device`,
otherwise the role refuses before formatting or changing `/etc/fstab`. An LV that the installer
already formatted xfs and mounted on the class root is kept as it is (`force: false`).

Pool filesystems are mounted with `nodev,nosuid,noexec` (`loop,` is added for a backing file). On a
host whose pools are already mounted, `ansible.posix.mount` updates `/etc/fstab` on the next run.
Hypothesis, not tried: the module remounts the mounted pool with the new options in the same run.
Check with `findmnt -o TARGET,OPTIONS /var/lib/libvirt/images/selfservice` after the run, and
remount by hand (`mount -o remount <root>`) if `noexec` is missing.
