# ansible-role-win_hw_inventory

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Ansible Galaxy](https://img.shields.io/badge/galaxy-realtime.win__hw__inventory-blue.svg)](https://galaxy.ansible.com/ui/standalone/roles/realtime/win_hw_inventory/)
[![CI](https://github.com/realtime/ansible-role-win_hw_inventory/actions/workflows/ci.yml/badge.svg)](https://github.com/realtime/ansible-role-win_hw_inventory/actions/workflows/ci.yml)

Collects hardware and OS inventory data from Windows endpoints via WMI/PowerShell
and writes a structured JSON file per host to the Ansible control node.

## Requirements

* Ansible core >= 2.20
* `ansible.windows` collection >= 1.11
* WinRM configured and reachable on all managed hosts

## Supported Platforms

| OS | Versions |
|---|---|
| Windows | 11 |
| Windows Server | 2016, 2019, 2022, 2025 |

> **Note:** Windows 10 reached end of life in October 2025 and is no longer
> a supported target. Minimum client OS is Windows 11.

## Role Variables

### `defaults/main.yml` — user-overridable

| Variable | Default | Description |
|---|---|---|
| `win_inventory_output_dir` | `/tmp/ansible_inventory` | Directory on the control node where JSON files are written. Created if absent. |
| `win_inventory_output_format` | `json` | Output format. Only `json` is currently implemented; `csv` is reserved. |
| `win_inventory_fetch_to_controller` | `true` | Write JSON to the control node. Set `false` to skip the write step. |

### `vars/main.yml` — internal, not user-overridable

These are loaded automatically and should not be overridden in playbooks.

| Variable | Value | Description |
|---|---|---|
| `win_inventory_ps_encoding` | `UTF8` | PowerShell output encoding for `win_shell` commands. |
| `win_inventory_disk_media_filter` | `Fixed hard disk media` | `Win32_DiskDrive.MediaType` value used to select the first fixed disk. |
| `win_inventory_nic_type_id` | `0` | `Win32_NetworkAdapter.AdapterTypeId` for physical Ethernet (excludes Wi-Fi, VPN). |

## Collected Data

Each host produces one JSON file named `<inventory_hostname>.json`:

```json
{
  "hostname": "DESKTOP-ABC123",
  "serial_number": "5CG1234XYZ",
  "cpu_model": "Intel(R) Core(TM) i7-1265U CPU @ 1.80GHz",
  "disk_size_gb": 476,
  "ram_gb": 16.0,
  "windows_version": "24H2",
  "hardware_model": "HP EliteBook 840 G9",
  "mac_address_ethernet": "A4:C3:F0:12:34:56"
}
```

| Field | WMI / Registry Source |
|---|---|
| `serial_number` | `Win32_BIOS.SerialNumber` |
| `cpu_model` | `Win32_Processor.Name` (first processor, trimmed) |
| `disk_size_gb` | `Win32_DiskDrive.Size` (first fixed disk, converted from bytes) |
| `ram_gb` | `Win32_ComputerSystem.TotalPhysicalMemory` (rounded to 2 dp) |
| `windows_version` | Registry `HKLM:\…\CurrentVersion\DisplayVersion` |
| `hardware_model` | `Win32_ComputerSystem.Manufacturer` + `.Model` |
| `mac_address_ethernet` | `Win32_NetworkAdapter` first physical Ethernet (`AdapterTypeId = 0`) |

## Task Flow

1. **Include vars** — `vars/main.yml` loaded automatically by Ansible.
2. **Preflight** — fail-fast assertions run before any host changes:
   - Ansible version is >= 2.20.
   - Target host is Windows (`ansible_os_family == 'Windows'`).
   - `win_inventory_output_dir` is defined and non-empty.
3. **WMI queries** — seven `ansible.windows.win_shell` tasks query WMI and
   the registry; all are `changed_when: false` (read-only).
4. **Ensure output directory** — creates `win_inventory_output_dir` on the
   control node (`delegate_to: localhost`). Skipped when
   `win_inventory_fetch_to_controller` is false.
5. **Write JSON** — renders `templates/inventory.json.j2` to
   `{{ win_inventory_output_dir }}/{{ inventory_hostname }}.json` on the
   control node. Skipped when `win_inventory_fetch_to_controller` is false.

## Example Playbook

```yaml
- name: Collect Windows hardware inventory
  hosts: windows_servers
  gather_facts: true
  roles:
    - role: realtime.win_hw_inventory
      vars:
        win_inventory_output_dir: /srv/inventory/hardware
```

## Out of Scope

* WinRM configuration or bootstrapping
* Active Directory integration
* Multi-disk aggregation (only the first fixed disk is collected)
* Non-Ethernet adapters (Wi-Fi and VPN virtual adapters are excluded by design)
* CSV output (reserved for a future extension)

## License

MIT

## Author

Bob Tanner, Real Time Enterprises, Inc.
