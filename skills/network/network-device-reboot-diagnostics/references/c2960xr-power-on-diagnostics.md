# Catalyst 2960XR Power-On Restart — Real Session

Device: `BRSPA1-F24-M-2960-AVSW01` (10.72.129.8)
Model: WS-C2960XR-48FPD-I
IOS: 15.2(2)E7, C2960X-UNIVERSALK9-M

## Scenario

User reported the switch had just rebooted. Connected via netbox_client_ro WebSSH proxy to find the cause.

## Diagnostic Commands and Output

### show version (key fields)

```
BRSPA1-F24-M-2960-AVSW01 uptime is 14 minutes
System returned to ROM by power-on
System restarted at 11:17:03 CST Fri Jul 3 2026
System image file is "flash:/c2960x-universalk9-mz.152-2.E7/c2960x-universalk9-mz.152-2.E7.bin"
Last reload reason: power-on
Last reset from power-on
```

Model/PSU info:
```
cisco WS-C2960XR-48FPD-I (APM86XXX) processor with 524288K bytes of memory.
Processor board ID FDO2248B0FF
Power supply part number: 341-0533-03
Power supply serial number: DCC2234Y39J
Model number: WS-C2960XR-48FPD-I
Configuration register is 0xF
```

### show reload

```
No reload is scheduled.
```

### show logging (post-reboot only — RAM buffer cleared)

```
Log Buffer (4096 bytes):
Jul  3 11:17:03 CST: %SYS-5-RESTART: System restarted --
Jul  3 11:18:50 CST: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/21, changed state to up
Jul  3 11:18:53 CST: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/21, changed state to up
Jul  3 11:18:55 CST: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan70, changed state to up
Jul  3 11:18:56 CST: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan60, changed state to up
Jul  3 11:18:59 CST: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan30, changed state to up
Jul  3 11:19:05 CST: %SYS-6-LOGGINGHOST_STARTSTOP: Logging to host 10.1.0.221 port 5514 started - reconnection
Jul  3 11:19:05 CST: %DHCP-6-ADDRESS_ASSIGN: Interface Vlan60 assigned DHCP address 10.72.128.141...
Jul  3 11:19:14 CST: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan200, changed state to up
Jul  3 11:19:14 CST: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan801, changed state to up
Jul  3 11:19:18 CST: %DHCP-6-ADDRESS_ASSIGN: Interface Vlan801 assigned DHCP address 10.72.143.43...
Jul  3 11:19:27 CST: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/23, changed state to down
Jul  3 11:19:28 CST: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/24, changed state to down
Jul  3 11:19:28 CST: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/23, changed state to down
Jul  3 11:19:29 CST: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/24, changed state to down
Jul  3 11:19:31 CST: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/23, changed state to up
Jul  3 11:19:32 CST: %LINK-3-UPDOWN: Interface GigabitEthernet1/0/24, changed state to up
Jul  3 11:19:32 CST: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/23, changed state to up
Jul  3 11:19:33 CST: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/24, changed state to up
Jul  3 11:21:28 CST: %SSH-5-SSH2_SESSION: SSH2 Session request from 10.1.0.222... Succeeded
```

### show clock

```
11:32:13.544 CST Fri Jul 3 2026
```

## Analysis

Three `show version` fields independently confirm the same cause:

| Field | Value | Interpretation |
|-------|-------|---------------|
| `System returned to ROM by` | `power-on` | Physical power cycle, not software crash |
| `Last reload reason` | `power-on` | No ambiguity — not a reload command |
| `Last reset from` | `power-on` | Consistent with the above |

**Excluded causes**:
- **Software crash**: would show `software crash` or `reload` — clean `power-on` rules this out
- **Scheduled reload**: `show reload` returns `No reload is scheduled`
- **Watchdog/hang**: No `%SYS-2-WATCHDOG`, `%CPUHOG`, or `%SYS-2-MALLOCFAIL` in logs
- **Stack split**: Single standalone switch, not stacked

**Conclusion**: Physical power loss — likely PDU trip, UPS failure, or accidental power cord disconnection. The switch uses a single power supply (PN 341-0533-03). No environmental alerts visible in the post-reboot logs.

**Recommended follow-up**:
1. Check the remote syslog server (10.1.0.221:5514) for pre-reboot logs — the on-board log buffer (4096 bytes) is RAM-based and was cleared on restart
2. Verify PSU health: `show power inline` (if accessible via direct SSH — blocked by Hermes agent blocklist)
3. Check PDU logs / UPS event history in the data center

## Hermes-Specific Notes

- `show environment` and `show power` were BLOCKED by the agent's hard-blocklist (keyword match). Use direct SSH if these are needed.
- Connection via `netbox_client_ro.execute_commands(ip, commands)` works correctly for Cisco IOS-XE devices through the WebSSH proxy.
- The output had partial echo/backspace artifacts from terminal interaction — the actual device output is still parseable.
