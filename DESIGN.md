# Design Document: ansible-role-win_hw_inventory

## Overview

This document is the authoritative spec for the `win_hw_inventory` Ansible role.
It collects key hardware and OS inventory data from Windows endpoints via
WMI/PowerShell and writes one structured JSON file per host to the Ansible
control node. The role is intended for environments where GUI-based inventory
is too slow or impractical.

Code that disagrees with this document is wrong. Flag the discrepancy and ask
before changing either side.

---

## Goals

* Collect a standardised set of hardware and OS facts from Windows hosts.
* Store results in a structured format suitable for reporting or downstream
  processing.
* Be reusable, idempotent, and easy to integrate into existing playbooks.

---

## Collected Facts

| Field | Source | Notes |
|---|---|---|
| Hardware Serial Number | `Win32_BIOS.SerialNumber` | |
| CPU Model | `Win32_Processor.Name` | First processor; trimmed of whitespace |
| Disk Size (GB) | `Win32_DiskDrive.Size` | First fixed disk only; converted from bytes (`// 1073741824`) |
| RAM (GB) | `Win32_ComputerSystem.TotalPhysicalMemory` | Converted from bytes; rounded to 2 decimal places |
| Windows Release Version | Registry `DisplayVersion` | Format: `24H2`, `23H2`, etc. Not from WMI. |
| Hardware Model | `Win32_ComputerSystem.Manufacturer` + `.Model` | Concatenated with a space |
| Ethernet MAC Address | `Win32_NetworkAdapter` | First physical Ethernet adapter (`AdapterTypeId = 0`); excludes Wi-Fi and VPN virtual adapters |

---

## Role Structure

```
ansible-role-win_hw_inventory/
├── defaults/
│   └── main.yml              # User-overridable defaults
├── vars/
│   └── main.yml              # Internal implementation constants (not user-overridable)
├── tasks/
│   ├── main.yml              # Primary task entry point
│   └── preflight.yml         # Fail-fast assertions
├── templates/
│   └── inventory.json.j2     # Output template
├── handlers/
│   └── main.yml              # Empty — no service restarts needed
├── meta/
│   ├── main.yml              # Galaxy metadata
│   └── argument_specs.yml    # Role argument documentation
├── DESIGN.md                 # This file
├── CLAUDE.md                 # AI assistant project notes
└── README.md
```

---

## Task Design

### `tasks/preflight.yml`

Included first, before any host interaction. Asserts:

* Ansible version is >= 2.20.
* Target host `ansible_os_family` is `Windows`.
* `win_inventory_output_dir` is defined and non-empty.

### `tasks/main.yml`

1. **Include preflight** — fail fast before touching any host.
2. **Gather WMI facts** via `ansible.windows.win_shell` with PowerShell
   (`Get-CimInstance`) for:
   - `Win32_BIOS` — serial number
   - `Win32_Processor` — CPU model
   - `Win32_DiskDrive` — first fixed disk size
   - `Win32_ComputerSystem` — RAM, manufacturer, model
   - `Win32_NetworkAdapter` — first physical Ethernet MAC
   - Registry `HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion` — `DisplayVersion`
3. **Register** each query result as an Ansible variable prefixed `win_hw_inventory_`.
4. **Ensure output directory** exists on the control node (`delegate_to: localhost`).
5. **Write output** — render `templates/inventory.json.j2` to
   `{{ win_inventory_output_dir }}/{{ inventory_hostname }}.json` on the
   control node (`delegate_to: localhost`).

All WMI query tasks use `changed_when: false` — they are read-only.

> **Module choice:** `ansible.windows.win_shell` is used (not `win_command`)
> because the queries involve PowerShell expressions and pipeline operators.
> `Get-CimInstance` is preferred over the deprecated `Get-WmiObject`.

---

## Variables

### `defaults/main.yml` — user-overridable

```yaml
win_inventory_output_dir: "/tmp/ansible_inventory"
win_inventory_output_format: "json"   # Only "json" is implemented; "csv" is reserved
win_inventory_fetch_to_controller: true
```

### `vars/main.yml` — internal, not user-overridable

```yaml
win_inventory_ps_encoding: "UTF8"
win_inventory_disk_media_filter: "Fixed hard disk media"
win_inventory_nic_type_id: 0   # Ethernet 802.3
```

---

## Output Format

One JSON file per host, named `<inventory_hostname>.json`, written to
`win_inventory_output_dir` on the control node. Each run overwrites the
previous file for the same host, making the role safe to re-run.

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

---

## Compatibility

| Requirement | Version |
|---|---|
| Ansible core | >= 2.20 |
| `ansible.windows` collection | >= 1.11 |
| Target OS | Windows 11, Windows Server 2016 / 2019 / 2022 / 2025 |
| WinRM | Must be configured on all managed hosts |

> **Windows 10:** Reached end of life October 2025. Not a supported target.

---

## Settled Decisions

These decisions are closed. Do not reopen without a strong reason; document
the new decision here if one is made.

* **WMI query method:** `ansible.windows.win_shell` with PowerShell
  `Get-CimInstance`. Rejected `win_command` (no pipeline support) and
  purpose-built WMI modules (unnecessary dependency).
* **Output location:** Control node via `delegate_to: localhost`. One JSON
  file per host named `<inventory_hostname>.json`. See open question #1 for
  the central-server alternative.
* **Disk selection:** First fixed disk only (`MediaType = "Fixed hard disk media"`).
  Multi-disk aggregation is out of scope.
* **NIC selection:** First physical Ethernet adapter (`AdapterTypeId = 0`).
  Wi-Fi and VPN virtual adapters are excluded by design.
* **Windows version source:** Registry `DisplayVersion` key, not WMI.
  WMI does not expose the semi-annual channel release string (e.g. `24H2`).
* **Variable prefix:** All registered task variables use the prefix
  `win_hw_inventory_` to satisfy the `.ansible-lint` `loop_var_prefix` rule
  and avoid namespace collisions.

---

## Out of Scope

* WinRM configuration or bootstrapping.
* Active Directory integration.
* Multi-disk aggregation (only first fixed disk collected).
* Non-Ethernet adapters (Wi-Fi, VPN virtual adapters excluded by design).

---

## Open Questions

Leave a `# TODO(open-q):` comment in any task that touches one of these.

1. Should output be written to the **control node** or pushed to a **central
   inventory server**? (Current default: control node via `delegate_to: localhost`.)
2. Is CSV output needed in addition to JSON for any reporting tools?
   (`win_inventory_output_format` has a `csv` stub but it is not yet implemented.)
3. Should the role also collect **IP address** alongside MAC address?
4. Any naming convention requirements for the output files?
   (Current: `<inventory_hostname>.json`.)

---

## Next Steps

1. ~~Review and approve this design document~~ ✓
2. ~~Scaffold the role directory structure~~ ✓
3. ~~Implement `tasks/main.yml` WMI queries~~ ✓
4. ~~Implement `templates/inventory.json.j2`~~ ✓
5. ~~Add `tasks/preflight.yml`~~ ✓
6. Lint pass — `pre-commit run --all-files` clean
7. Molecule scenario — scaffold `molecule/default/` with WinRM target
8. Pytest test suite — `molecule/default/tests/` covering output file content
9. CSV output — implement if open question #2 is resolved
