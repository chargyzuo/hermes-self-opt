# DHCP Relay Failure in VXLAN Fabric — Real Session Trace

## Scenario

**Device**: CNHGH30-F03-B-S6730-DSW01 (leaf, mgmt 100.82.1.9)
**Topology**: Leaf → Spine/Border (CSW01 100.82.1.1) → FW (192.168.61.30) → SDWAN → BlueCat DHCP (10.91.0.39, 10.92.6.7)
**User**: Connected to ASW04 GE0/0/39, 802.1X authenticated, MAC 44:67:52:0c:9e:e8, VLAN 203
**Problem**: Cannot get DHCP IP. DHCP server reports no requests received.

## Key Diagnostic Commands Used

### On Leaf (S6730 DSW01)

```bash
# VNI check — 203 was the only VNI DOWN
dis vxlan vni
dis vxlan vni 203 verbose

# DHCP relay config
dis dhcp relay interface Vbdif203

# VXLAN tunnel check — L3 tunnel to spine was UP
dis vxlan tunnel
dis vxlan tunnel 545 verbose

# EVPN route check
dis bgp evpn peer
dis bgp evpn all routing-table | include :203

# L3 connectivity test — source-specific
ping -vpn-instance Office -a 10.89.114.1 192.168.61.25    # → CSW Vlanif → OK
ping -vpn-instance Office -a 10.89.114.1 192.168.61.30    # → FW → OK
ping -vpn-instance Office -a 10.89.114.1 10.91.0.39       # → DHCP → FAILS
ping -vpn-instance Office -a 100.82.4.129 10.91.0.39      # → known-good VBDIF → OK

# ARP check
dis arp interface Vbdif203
```

### On Spine/Border (S12700 CSW01)

```bash
dis ip routing-table vpn-instance Office 10.89.114.0
dis current-configuration interface Vlanif3203
ping -vpn-instance Office -a 192.168.61.25 10.91.0.39     # spine itself → FW → FAILS
```

## Critical Insight

Vbdif201 (100.82.4.129) could reach the DHCP server but Vbdif203 (10.89.114.1) could not — even though both used the exact same L3 VXLAN tunnel (ID 545, VNI 10002) in the same Office VRF with the same default route. The L3 tunnel was UP.

This proved the issue was NOT VXLAN fabric. The FW confirmed traffic FROM 10.89.114.1 reached it and was allowed, but return traffic never arrived. Root cause: **SDWAN/upstream had no route for 10.89.114.0/24 pointing back to the FW.**

Vbdif202 (10.68.46.1) worked fine — meaning that subnet was already routed upstream.

## Pitfalls Encountered

- **VNI 203 DOWN** initially blamed but was irrelevant — single-leaf VNI, no remote VTEPs
- **CSW own-ping failure** was misleading — DHCP server (BlueCat) doesn't respond to ICMP
- **Device name suffix** — user gave `DSW01z` but NetBox had `DSW01`
