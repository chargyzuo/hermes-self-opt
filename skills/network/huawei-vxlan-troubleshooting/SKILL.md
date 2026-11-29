---
name: huawei-vxlan-troubleshooting
description: Diagnose VXLAN/EVPN issues on Huawei VRP (S6730, S12700) — DHCP relay failure through VXLAN fabric, L2 vs L3 VNI state, traffic flow analysis through leaf→spine→FW→SDWAN, EVPN route verification, forward vs return path isolation.
category: network
---

# Huawei VXLAN/EVPN Troubleshooting

Systematic diagnostics for VXLAN/EVPN issues on Huawei VRP switches (S6730 leaf, S12700 spine/border). Covers DHCP relay failure in VXLAN fabric, L2/L3 VNI behavior, traffic flow analysis, and return path routing.

Use the `mcp_switch_switch_execute` tool (or direct Python fallback via `netbox_client_ro`) to run commands.

## Key Architecture Principles

### L2 VNI vs L3 VNI Independence

On Huawei VXLAN/EVPN:

- **L2 VNI** (e.g. VNI 203) — handles L2 VXLAN bridging: MAC learning, BUM flooding to remote VTEPs. Its state **does NOT affect** L3 forwarding through the fabric.
- **L3 VNI** (e.g. VNI 10002 for Office VRF) — handles L3 VXLAN routing between VRFs across the fabric. Its tunnel is independent of any specific L2 VNI.
- **A VBDIF can be UP and functional for local subnet traffic even when its BD's L2 VNI is DOWN.**
- **VNI DOWN is NORMAL** when a BD/VNI only exists on one leaf (no remote VTEP to peer with).

### VBDIF Traffic Flow to External Network

```
Leaf (Vbdif) → L3 VXLAN Tunnel → Spine/Border (CSW)
  → VRF Default Route → FW → SDWAN → External Server
```

**Critical**: The L3 VXLAN tunnel is a shared resource — ALL VBDIFs in the same VRF use the same L3 VNI tunnel. If one VBDIF can reach an external server but another in the same VRF cannot, the issue is NOT the VXLAN tunnel. It's either:
1. The FW/SDWAN filtering on source IP
2. Missing return route for the specific subnet upstream

## Diagnostic Workflow

### Phase 1: Check VNI and Tunnel State

```bash
# Check ALL L2 VNIs — look for any that are DOWN
dis vxlan vni

# Detailed VNI state
dis vxlan vni <vni-id> verbose
# Key fields: State (up/down), Peer List (empty=no remote VTEPs)

# Check L3 VXLAN tunnels
dis vxlan tunnel
# Look for both l2 dynamic AND l3 dynamic tunnels to the spine/border
# L3 tunnel must be UP

# Check NVE interface
dis interface Nve1
dis current-configuration interface Nve1
```

### Phase 2: Verify EVPN Control Plane

```bash
# Check BGP EVPN peer state
dis bgp evpn peer
# Must be "Established"

# Check specific VNI routes
dis bgp evpn all routing-table | include :<vni>
# Look for RD matching <leaf-ip>:<vni>

# Check EVPN instance config
dis evpn vpn-instance name <name>
dis current-configuration | begin evpn vpn-instance <name>
# Verify: route-distinguisher, vpn-target export/import

# On spine/border: verify received routes
# Must see the leaf's VNI routes
```

### Phase 3: Test L3 Connectivity Step by Step

**Test local subnet first (verifies BD/VBDIF are working):**

```bash
# Ping local host in same subnet
ping -vpn-instance <vrf> <local-host-ip>

# Ping from Vbdif gateway
ping -vpn-instance <vrf> -a <vbdif-ip> <local-host-ip>
```

**Test L3 VXLAN tunnel to spine (verifies VXLAN fabric is functional):**

```bash
# Ping spine's Vlanif/VBDIF in same VRF (the FW-facing interface)
ping -vpn-instance <vrf> -a <vbdif-ip> <spine-vlanif-ip>
```

**Test through FW:**

```bash
# Ping FW's interface IP
ping -vpn-instance <vrf> -a <vbdif-ip> <fw-ip>
```

**Test external server:**

```bash
# This may fail if server doesn't respond to ICMP
ping -vpn-instance <vrf> -a <vbdif-ip> <external-server-ip>
```

**Compare against a known-working VBDIF in the same VRF:**

```bash
# Known-good VBDIF (e.g. 100.82.4.129)
ping -vpn-instance <vrf> -a <known-good-vbdif-ip> <external-server-ip>

# Problematic VBDIF (e.g. 10.89.114.1)
ping -vpn-instance <vrf> -a <problem-vbdif-ip> <external-server-ip>
```

If the known-good VBDIF works but the problematic doesn't, the issue is in the return path — the FW/SDWAN/upstream doesn't have a route back to the problematic subnet.

### Phase 4: Verify Return Path on Spine/Border

```bash
# On spine/border (CSW):
dis ip routing-table vpn-instance <vrf> <problem-subnet>
# Should show: next-hop = leaf IP via VXLAN

# Test from spine itself to external server
ping -vpn-instance <vrf> -a <spine-fw-facing-ip> <external-server-ip>
# If this also fails, the issue is at/beyond the FW/SDWAN

# Check FW-facing interface
dis current-configuration interface <fw-vlanif>
```

### Phase 5: Differentiate Forward vs Return Path

**Ask the FW team to confirm:**
1. Does the FW see traffic FROM the problematic source IP?
2. Is it ALLOWED by policy?
3. Does the FW see the **return** traffic FROM the external server?
4. If forward is allowed but return is not seen → **upstream/SDWAN side has no route back**

### Phase 6: Check DHCP Relay Specifics

```bash
# On leaf switch:
dis dhcp relay interface Vbdif<id>
# Verify: server group, gateway address, anycast re-route

dis dhcp relay statistics
# Compare packet counts across interfaces

dis dhcp server group bluecat
# Verify DHCP server IPs
```

## Command Reference

### Huawei S6730/S12700 VXLAN Diagnostics

| Command | Purpose |
|---------|---------|
| `dis vxlan vni` | List all VNIs with state |
| `dis vxlan vni <id> verbose` | Detailed VNI info (peer list, BD) |
| `dis vxlan tunnel` | All VXLAN tunnels with state |
| `dis vxlan tunnel <id> verbose` | Detailed tunnel info |
| `dis interface Nve1` | NVE interface state |
| `dis bgp evpn peer` | BGP EVPN peer state |
| `dis bgp evpn all routing-table` | Full EVPN routing table |
| `dis evpn vpn-instance name <name>` | EVPN instance config |
| `dis nve interface` | NVE interface details |
| `dis bridge-domain <id>` | BD state and VLAN binding |
| `dis ip interface Vbdif<id>` | VBDIF L3 state |
| `dis dhcp relay interface Vbdif<id>` | DHCP relay config per interface |
| `dis dhcp relay statistics` | Global DHCP relay stats |
| `dis vxlan vni | include down` | Find ALL down VNIs |

### On Spine/Border (S12700)

| Command | Purpose |
|---------|---------|
| `dis ip routing-table vpn-instance <vrf> <subnet>` | Verify return route exists |
| `ping -vpn-instance <vrf> -a <local-ip> <target>` | Test connectivity from spine |
| `dis bgp evpn all routing-table` | Check received EVPN routes |
| `dis current-configuration interface Vlanif<id>` | FW-facing interface config |

## Pitfalls

- **VNI DOWN ≠ L3 broken** — L2 VNI state is independent of L3 VXLAN forwarding through the L3 VNI. Don't confuse them.
- **Single-leaf VNI will always be DOWN** — VNIs with no remote VTEP have empty peer lists and show DOWN state. This is expected behavior.
- **Ping from Vbdif to FW succeeds but ping to external server fails** → almost always a return path/routing issue upstream, not a VXLAN issue.
- **CSW own-ping failure may be misleading** — some DHCP servers (BlueCat, Infoblox) don't respond to ICMP. Forward-path-only testing (e.g., asking the FW team to look for egress packets) may be needed.
- **Same VRF, same default route, different VBDIFs** — if one works and another doesn't, compare their **source IP ranges**. 10.x.x.x subnets may not be routed upstream while 100.82.x.x (Office subnets) are.
- **Device name suffix mismatch** — User-supplied device names may have extra suffixes (e.g. DSW01z) not present in NetBox. Always search with `q=` (fuzzy) if `name=` exact match returns nothing.
