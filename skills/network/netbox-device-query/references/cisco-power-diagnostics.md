# Cisco Catalyst Power Diagnostics

Common Cisco IOS commands for diagnosing power/PSU/PoE issues on Catalyst 9200/9300/9500 series switches.

## Power Supply Diagnostics

```bash
# Overall environment status (best single command — shows all sensors, fans, PSUs)
show environment all

# Power supply status only
show environment power supply
# or
show power supply

# Inline power (PoE) budget and per-port status
show power inline

# PoE detail for a specific port
show power inline gi1/0/42

# PoE police settings per port
show power inline police

# POST results (power-on self test, including inline power controller tests)
show post

# Chassis inventory (PSU PID and serial numbers)
show inventory
```

## Log Analysis for Power Issues

```bash
# All power-related messages
show logging | include ILPOWER

# PSU signal faults
show logging | include FRU_PS

# Environmental / power-supply messages
show logging | include (POWER|power|PS)
```

## Common Log Messages & Meanings

### PSU Failures (`%PLATFORM_FEP-1-FRU_PS_SIGNAL_FAULTY`)
- **"signal on power supply B is faulty"** — PSU hardware fault or lost AC input.
- **"No Input Power"** in `show environment all` output = PSU has no AC feed (bad cable, dead PDU port, failed PSU).
- Check: cabling, PDU outlet status, swap PSU positions to isolate.

### PoE Controller Errors (`%ILPOWER-3-CONTROLLER_PORT_ERR`)
- **"Power given, but State Machine Power Good wait timer timed out"** — PoE controller detected a PD, started delivering power, but PD did not signal "Power Good" within the timeout window.
- Typical cycle (1.5-2 hr pattern):
  1. `%ILPOWER-5-DETECT` — PD detected, power applied
  2. `%ILPOWER-3-CONTROLLER_PORT_ERR` — PD failed to acknowledge (90s later)
  3. `%ILPOWER-5-IEEE_DISCONNECT` ×2 — PD removed (immediately + 10s later)
- Root causes (in order of likelihood):
  1. **PD device fault** — AP/camera power circuitry bad
  2. **Cable fault** — excessive resistance on power pairs (bad crimp, long run >100m, corrosion)
  3. **Port PoE controller fault** — hardware issue on this specific switch port
  4. **Power budget mismatch** — PD draws more than `power inline static` allocation

### Troubleshooting Steps
1. Check port description: `show interfaces description | include Gi1/0/X`
2. Check port status: `show interfaces Gi1/0/X`
3. Try switching to `auto` mode: `power inline auto` (oppose to `static`)
4. Test same PD on a different switch port
5. Test a known-good PD on the suspect port
6. Replace cable between switch and PD

## Cisco vs Huawei CLI Quick Reference

| Action | Cisco | Huawei |
|--------|-------|--------|
| Disable paging | `terminal length 0` | `screen-length 0 temporary` |
| Disconnect | `exit` | `quit` |
| Interface status | `show ip interface brief` | `dis ip interface brief` |
| Version | `show version` | `dis version` |
| MAC table | `show mac address-table` | `dis mac-address` |
| ARP | `show arp` | `dis arp` |
| Running config | `show running-config` | `dis current-configuration` |
