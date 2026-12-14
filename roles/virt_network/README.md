## Role to configure network on virtualization node

The role creates NetworkManager bridge devices for virtual machines, removes the libvirt `default`
network if it exists, and sets up forwarding between firewalld zones.

### Variable to create bridge devices and connections to use for virtual machines

`virt_network_bridges` (default `[]`) is a list of dictionaries. The role prefixes `br-` to the name
of the device and of the connection.

| Key | Default | Meaning |
| --- | --- | --- |
| `name` | required | Bridge name; the device and connection are `br-<name>`. |
| `state` | `present` | `present` or `absent`. |
| `ip4` | not set | IPv4 address with prefix, for example `10.10.0.1/24`. |
| `method4` | `manual` | IPv4 method of the connection. |
| `method6` | `disabled` | IPv6 method of the connection. |
| `zone` | `internal` | firewalld zone of the connection. |

The bridges have no ports and STP is off.

```yml
---
virt_network_bridges:
  - name: mgmt
    state: present
    ip4: 10.10.0.1/24

  - name: l2-fabric
    state: absent
    method4: disabled
    method6: disabled

  - name: ext
    state: absent
    ip4: "{{ ext_gateway }}"
```

### Firewalld

The role enables masquerade in zone `public` and forwarding in zone `internal`, and installs the
policy `/etc/firewalld/policies/internal-public.xml` (`internal` to `public`, target `ACCEPT`).
When that file changes, a handler runs `firewall-cmd --reload`. This is the only global reload of
the role: `ansible.posix.firewalld` cannot manage policies, so the policy file is written directly
and firewalld has to read it. Nothing else the role does reloads firewalld. The reload does not
touch the nftables table `inet infralab_selfservice_egress` of the role `lab_selfservice`.
