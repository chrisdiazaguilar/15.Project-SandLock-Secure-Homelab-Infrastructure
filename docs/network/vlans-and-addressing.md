# VLAN and addressing reference

These names were read from the OPNsense assignments on November 27, 2026. Each interface uses parent `igb2`.

| VLAN | OPNsense assignment | Interface | IPv4 test status |
|---|---|---|---|
| 10 | SERVERS | `vlan02` | DNS, HTTPS egress and household ICMP block checked. |
| 20 | WORKSTATIONS | `vlan03` | DNS, HTTPS egress and household ICMP block checked. |
| 30 | STORAGE | `vlan04` | DNS, HTTPS egress and household ICMP block checked. |
| 40 | WIFIUSERS | `vlan05` | DNS, HTTPS egress and household ICMP block checked. |
| 50 | SECURITY | `vlan06` | DNS, HTTPS egress and household ICMP block checked. |
| 60 | IOT | `vlan07` | DNS, HTTPS egress and household ICMP block checked. |
| 70 | LAB | `vlan08` | DNS, HTTPS egress and household ICMP block checked. |
| 80 | ACCESSPOINTS | `vlan09` | DNS, HTTPS egress and household ICMP block checked. |
| 99 | MANAGEMENT | `vlan01` | Gateway, DNS, fresh web GUI login, and [household ICMP block](../../CHANGELOG.md#2026-11-28--management-household-isolation-verified) checked. |

See the [current checkpoint](../roadmap/next-steps.md) for remaining validation.
