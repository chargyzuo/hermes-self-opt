# Cisco CLI Quirks via NetBox WebSSH Proxy

## Pipe Character Issues

Complex regex with `|` (pipe) in commands like `show ... | include A|B|c`
can cause terminal corruption through the WebSSH proxy — backspace characters,
garbled output, or truncated results.

### Rule: One keyword per `include`

```text
# DO (simple, works):
show logging | include Jul  6.*THRESHOLD
show logging | include Jul  6.*STORM
show logging | include Jul  6.*DHCP

# DON'T (complex regex, breaks):
show logging | include (THRESHOLD|STORM|DHCP)
show logging | include Jul  6.*(BROADCAST|broadcast|storm)
```

### Why This Happens

The WebSSH proxy terminal emulation doesn't handle the shell interpretation of `|`
inside an already-piped command well. The backspace characters you see (`\b`) are the
terminal trying to "erase" what it thinks is a typo.

## Log Buffer Timeout

When the logging buffer is flooded (e.g., PKI certificate spam), unfiltered
`show logging` can take minutes to complete, exceeding the MCP timeout.

### Mitigation

Always narrow by timestamp first:
```text
show logging | include Jul  6 08
show logging | include Jul  6 09
show logging | include Jul  6 10
```

Then filter further by keyword on those already-narrowed results.

## DNS/SSH is the Wrong Path

When given a device **hostname** (not IP), NEVER try `ping`, `dig`, `nslookup`,
or direct `ssh` first. These devices:
- Are behind NetBox's WebSSH proxy
- Don't resolve on the local network
- Don't accept direct SSH

**Correct flow:** `get_device_ip.py "HOSTNAME"` → `netbox_client_ro.execute_commands(IP, commands)`.

Even if DNS were working, direct SSH wouldn't — the WebSSH proxy adds SSO auth
and session management that direct connections lack.
