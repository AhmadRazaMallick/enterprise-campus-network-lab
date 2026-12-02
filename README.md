# Project 1 — Multi-VLAN Enterprise Campus & Dual-ISP Redundant Network

A Cisco Packet Tracer campus lab for L1/L2 network engineering and NOC practice. The design gives staff and administrators separate subnets, relays DHCP to a server VLAN, and keeps a simulated Internet destination reachable through either edge router.

**Validation status:** Build guide and expected results are provided. Live results are pending. Record the Packet Tracer version, observed behavior and screenshots when running the lab.

## Topology

```text
                     ISP-ROUTER | Lo0 8.8.8.8/32
                         /                 \
                 WAN-A /30                 WAN-B /30
                     /                         \
               R1-EDGE                       R2-EDGE
                     \                         /
                      VLAN 99 | HSRPv2 10.0.0.1
                                 |
                             SW-CORE-L3
                       Po1 /             \ Po2
                   2 x LACP               2 x LACP
                     /                         \
               SW-ACCESS-1                 SW-ACCESS-2
                local Po1                   local Po1
               Staff / Admin           Staff / DHCP / Web
```

Two Catalyst 2960-24TT access switches connect to one Catalyst 3560-24PS core. Three Cisco 1941 routers provide the two edges and the simulated ISP. The two WAN circuits share one upstream router. The core and that router are single points of failure.

## Addressing and forwarding

| Segment | Addressing | Purpose |
|---|---|---|
| VLAN 10 | 192.168.10.0/24, gateway .1 | Staff PCs use DHCP, .100–.149 |
| VLAN 20 | 192.168.20.0/24, gateway .1 | Admin PC .10, switch management .11 and .12, DHCP test pool .100–.119 |
| VLAN 30 | 192.168.30.0/24, gateway .1 | DHCP server .10 and HTTP server .20 |
| VLAN 99 | 10.0.0.0/29 | HSRP VIP .1, R1 .2, R2 .3, core .4 |
| WAN-A | 203.0.113.0/30 | ISP .1, R1 .2 |
| WAN-B | 198.51.100.0/30 | ISP .1, R2 .2 |
| ISP loopback | 8.8.8.8/32 | Simulated ICMP target |

- The core routes between VLANs. Its static default points to the HSRP VIP. OSPF area 0 gives both edges return routes to the campus.
- R1 normally wins HSRP at priority 105. Tracking its WAN lowers its priority to 95, allowing R2 at 100 to preempt. Each edge overloads its own WAN address. Existing PAT sessions can break during failover.
- The core relays DHCP from VLANs 10 and 20. The staff ACL permits DHCP. It also permits HTTP to SRV-WEB. It denies other staff traffic to the server subnet and blocks staff access to the admin subnet. SSHv2 management on campus devices is restricted to the admin PC.

## Reproduce the lab

1. Open the [lab build manual](docs/Project_01_Enterprise_Campus_Lab_Manual.pdf). Place the listed devices and cable the exact ports.
2. Apply the switch and router configurations. Set private lab credentials, generate RSA keys at the prompt, and save the configurations.
3. Configure the two DHCP pools and enable HTTP on the web server. Set both staff PCs to DHCP.
4. Verify two bundled members per channel, two OSPF neighbors on the core, R1 active, and client-sourced PAT before injecting a fault.
5. Run one test at a time, restore the baseline, and save the working topology as `lab/enterprise-campus.pkt`.

## Verification and evidence

| Test | Action | Acceptance criterion | Live result |
|---|---|---|---|
| LACP member loss | Shut core Fa0/1 | Po1 stays up on Fa0/2. Staff reaches its gateway and 8.8.8.8. | Pending |
| Edge failover | Shut R1 G0/1 with tracking enabled | R2 becomes active. A fresh client ping succeeds and R2 shows inside global 198.51.100.2. Restore R1 and verify failback. | Pending |
| DHCP and policy | Renew a staff lease, browse the web server, then ping the admin PC | Correct staff lease and gateway, HTTP succeeds, admin ping fails, matching ACL counters rise. | Pending |

If WAN tracking is unavailable or ineffective in the installed image, record that limitation. Restore the WAN, then reload R1 to demonstrate router-loss failover. Record router loss separately from WAN-only tracking.

| Device | Verification commands |
|---|---|
| Core | `show etherchannel summary`, `show interfaces trunk`, `show ip ospf neighbor`, `show ip route`, `show access-lists STAFF-IN` |
| Edges | `show standby brief`, `show standby`, `show ip route 192.168.10.0`, `show ip nat translations`, `show ip nat statistics` |

## Repository layout

```text
README.md
docs/Project_01_Enterprise_Campus_Lab_Manual.pdf
lab/enterprise-campus.pkt
configs/
  SW-ACCESS-1.txt
  SW-ACCESS-2.txt
  SW-CORE-L3.txt
  R1-EDGE.txt
  R2-EDGE.txt
  ISP-ROUTER.txt
screenshots/01-baseline.png
screenshots/02-lacp-member-loss.png
screenshots/03-hsrp-pat-failover.png
screenshots/04-dhcp-acl.png
```

Export each device's running configuration after testing. Publish sanitized configurations and use lab-only credentials in the shared topology.
