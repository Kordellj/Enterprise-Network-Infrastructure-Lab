# Command guide

These are lab commands and repeatable checks grouped by purpose. Arguments illustrate the departmental build. This guide reconstructs the workflow and does not represent a continuous session.

| Packet Tracer PC | Question answered |
|---|---|
| `ipconfig` | Which IPv4 address, mask and gateway are active? |
| `ipconfig /all` | Which adapter, MAC and DNS settings apply? |
| `ipconfig /release` then `ipconfig /renew` | Can the client relinquish its lease and acquire updated options? |
| `ping 192.168.10.5` | Does the server return ICMP replies? |
| `tracert 192.168.10.5` | Which hops respond as the packet TTL increases? |
| `arp -a` and `arp -d` | What mappings exist, and what changes after clearing the cache and retesting? |
| `nslookup intranet.company.test` | Which resolver answered and what result did it return? |

| Device and mode | Command | Purpose |
|---|---|---|
| IOS user EXEC | `enable` | Enter privileged EXEC |
| Privileged EXEC | `configure terminal` | Enter global configuration |
| Global | `interface gigabitEthernet0/0` | Select the IT port |
| Interface | `ip address 192.168.10.1 255.255.255.0` | Assign the IT gateway and prefix |
| Interface | `no shutdown` | Remove administrative shutdown |
| Router EXEC | `show ip interface brief` | Compare addresses and link/protocol state |
| Router EXEC | `show ip route` | Check connected and local routes |
| Router EXEC | `show arp` | Inspect IPv4 neighbor mappings |
| Switch EXEC | `show mac address-table` | Check learned source MACs and ports |
| Global | `ip dhcp excluded-address 192.168.10.1 192.168.10.9` | Keep infrastructure addresses outside the reconstructed allocation range |
| Global | `ip dhcp pool IT-DEPARTMENT` | Enter the named pool |
| DHCP pool | `network 192.168.10.0 255.255.255.0` | Define the served subnet |
| DHCP pool | `default-router 192.168.10.1` | Supply the local gateway |
| DHCP pool | `dns-server 192.168.10.5` | Supply the resolver |
| Router EXEC | `show ip dhcp binding` | Match leases to clients |
| Router EXEC | `show ip dhcp pool` | Inspect pool size, exclusions and use |
| Privileged EXEC | `copy running-config startup-config` | Save active configuration for the next boot |

[Return to project](../README.md)
