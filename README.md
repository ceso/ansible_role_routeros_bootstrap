<!-- roles/ansible_role_routeros_bootstrap/README.md -->

# ansible_role_routeros_bootstrap

[![Molecule](https://github.com/ceso/ansible_role_routeros_bootstrap/actions/workflows/molecule.yml/badge.svg)](https://github.com/ceso/ansible_role_routeros_bootstrap/actions/workflows/molecule.yml)

First setup of a MikroTik RouterOS device: renders a script with the management ports, users, services, certificate and a basic firewall, uploads it and runs it on a factory reset. An access point then gets its Wi-Fi package and reboots once more.

> [!WARNING]
> This role factory-resets the device.

# Requirements

- RouterOS 7.24 or later, reachable at the factory address `192.168.88.1`
- The machine that runs Ansible plugged into the LocalOOB port, with an address in `192.168.88.0/24` for the factory login and `routeros_bootstrap_localoob_admin_ip` for the rest
- The collections in `requirements.yml` and the Python packages in `requirements.txt`

# Role variables

## Management ports

| Name | Description | Default |
|------|-------------|---------|
| `routeros_bootstrap_mgmt_nic_name` | Management port | `"ether8"` |
| `routeros_bootstrap_mgmt_ip` | Address of the device on the management network | `"192.168.3.2"` |
| `routeros_bootstrap_mgmt_netmask` | Prefix length, with the slash | `"/24"` |
| `routeros_bootstrap_localoob_nic_name` | Port for local emergency access | `"ether7"` |
| `routeros_bootstrap_localoob_ip` | Address of the device on that port, in a `/30` | `"192.168.4.1"` |
| `routeros_bootstrap_localoob_admin_ip` | The other address of the `/30`, for the computer you plug in | `"192.168.4.2"` |
| `routeros_bootstrap_localoob_allowed_mac_addrs` | Computers allowed on that port | `["1A:2B:3C:4D:5E:6F"]` |

## Bastion host

The host on the management network that runs Ansible.

| Name | Description | Default |
|------|-------------|---------|
| `routeros_bootstrap_bastion_host_ip` | IPv4 address | `"192.168.3.1"` |
| `routeros_bootstrap_bastion_host_mac_addr` | MAC address | `"4A:5B:6C:7D:8E:9F"` |
| `routeros_bootstrap_bastion_host_comment` | Comment on the device | `"Goku"` |

## Users

New passwords need at least 16 characters, with lower case, upper case, a digit and a symbol.

| Name | Description | Default |
|------|-------------|---------|
| `routeros_bootstrap_default_admin_password` | Current password of the factory user `admin`, required | `""` |
| `routeros_bootstrap_local_admin_user` | Your admin user, required | `""` |
| `routeros_bootstrap_local_admin_password` | Required | `""` |
| `routeros_bootstrap_local_admin_ssh_pubkey` | Required | `""` |
| `routeros_bootstrap_local_admin_ssh_private_key_file` | File with the private key, only used on an access point; empty uses the SSH agent or the default keys in `~/.ssh` | `""` |
| `routeros_bootstrap_local_admin_ssh_pubkey_temp_file` | File name on the device while the key is imported | `"{{ routeros_bootstrap_local_admin_user }}"` |
| `routeros_bootstrap_svc_automation_user` | API user for Ansible, required, not `full`, `read` or `write` | `""` |
| `routeros_bootstrap_svc_automation_password` | Required | `""` |
| `routeros_bootstrap_svc_automation_allowed_address` | Addresses the API user may connect from, comma-separated | `"{{ routeros_bootstrap_bastion_host_ip }},{{ routeros_bootstrap_localoob_admin_ip }}"` |

## Device

| Name | Description | Default |
|------|-------------|---------|
| `routeros_bootstrap_device_mode` | `router`, `switch` or `ap` | `"router"` |
| `routeros_bootstrap_configure_wifi` | Install the `wifi-qcom` package on an access point that supports it | `true` |
| `routeros_bootstrap_configure_legacy_wifi` | Otherwise install the `wireless` package | `true` |
| `routeros_bootstrap_ssh_port` | SSH port | `22` |
| `routeros_bootstrap_winbox_port` | WinBox port | `8291` |
| `routeros_bootstrap_api_ssl_port` | API port (TLS) | `8729` |
| `routeros_bootstrap_static_dns` | Static DNS entries with `name`, `address` and `comment` | `[]` |
| `routeros_bootstrap_rendered_scripts_path` | Local folder for the script | `"./rendered_scripts"` |
| `routeros_bootstrap_script_suffix` | End of the script name, after the inventory hostname | `"_bootstrap.rsc"` |

# Dependencies

None.

# Example Playbook

```yaml
- name: Bootstrap RouterOS device
  hosts: router01
  gather_facts: false
  roles:
    - role: ansible_role_routeros_bootstrap
      routeros_bootstrap_localoob_allowed_mac_addrs:
        - "1A:2B:3C:4D:5E:6F"
      routeros_bootstrap_bastion_host_mac_addr: "4A:5B:6C:7D:8E:9F"
      routeros_bootstrap_default_admin_password: "{{ vault_factory_password }}"
      routeros_bootstrap_local_admin_user: "alice"
      routeros_bootstrap_local_admin_password: "{{ vault_admin_password }}"
      routeros_bootstrap_local_admin_ssh_pubkey: "{{ lookup('ansible.builtin.file', '~/.ssh/id_ed25519.pub') }}"
      routeros_bootstrap_svc_automation_user: "ansible"
      routeros_bootstrap_svc_automation_password: "{{ vault_api_password }}"
```

# Tags

`render` only writes the script; `deploy` and `bootstrap` also reset the device.

# License

MIT

<!-- eof -->
