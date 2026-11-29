# Syslog Analysis in Troubleshooting Docs

## Cisco PKI Certificate Expiry Noise

`%PKI-3-CERTIFICATE_INVALID_EXPIRED` fires every 5 seconds when a certificate is expired.
This can completely flood the log buffer, making `show logging` nearly useless.

**Impact:**
- `show logging` without filters times out or returns thousands of useless lines
- Even `exclude CERTIFICATE` can time out because the switch still has to scan all entries
- Non-PKI events are buried under the noise

**Workaround:**
- Use `show logging | include <timestamp>` to narrow the time window before filtering
- Search for specific keywords that would NOT match PKI: `THRESHOLD_VIOLATION`, `STORM_CONTROL`, `port.*down`
- Example: `show logging | i Jul  6 08.*THRESHOLD`

## CPU Policer Drops Are Silent

Cisco IOS-XE control plane policer drops (queue 3 ICMP_GEN, queue 12 BROADCAST, etc.)
are **hardware-level silent drops** — they do NOT generate syslog events.

**Evidence sources, in priority order:**
1. Real-time CLI: `show platform hardware fed switch active qos queue stats internal cpu policer`
2. Real-time CLI: `show platform software fed switch active punt cpuq rates`
3. Interface counters: `show int PoXXX | i broadcast`
4. Syslog: only useful for collateral effects (e.g., SFP threshold violations, interface state changes)

**Documentation rule:** When writing a troubleshooting doc for broadcast-storm/CPU-drop incidents,
cite the real-time CLI output (from OCR'd screenshots) as primary evidence. Syslog is secondary
at best.
