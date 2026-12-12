# Enterprise Network Infrastructure and Troubleshooting Lab

**Kordell Jackson · Independent Cisco Packet Tracer project · December 2026**

An HR workstation could ping the intranet server four times without losing a packet. The same workstation could not find the site by name. That difference narrowed the investigation to DNS and gave me a way to test the repair from the employee's perspective.

![Jackson Technologies employee intranet loaded by name on PC2](screenshots/Lab-05/employee-intranet.png)

*PC2 displaying the internal site after I recreated the DNS record.*

## Business scenario and architecture

Jackson Technologies is a fictional company. IT and HR need separate local networks, automatic client configuration and access to one employee site. I built the network in stages, then rebuilt the routed topology from scratch. All work shown here took place in a personal simulation, separate from my employment.

```mermaid
flowchart TD
    R["Cisco 1941 • IOS DHCP"]
    R ---|G0/0| I["IT • Catalyst 2960"]
    R ---|G0/1| H["HR • Catalyst 2960"]
    I --- A["IT clients"]
    I --- S["DNS and HTTP • 192.168.10.5"]
    H --- B["HR clients"]
```

| Department | Network | Gateway | IOS DHCP pool | Captured leases |
|---|---|---|---|---|
| IT | 192.168.10.0/24 | 192.168.10.1 | IT-DEPARTMENT | .10 and .11 |
| HR | 192.168.11.0/24 | 192.168.11.1 | HR-DEPARTMENT | .10 and .11 |

The static server uses **192.168.10.5**, mask **255.255.255.0** and gateway **192.168.10.1**. Both pools direct clients to that DNS server for `intranet.company.test`.

[Follow an HR request through the network](docs/Network-Architecture.md) · [Review the incident log](docs/Troubleshooting-Incidents.md)

## Implementation and validation

| Lab | Objective | Evidence and outcome |
|---|---|---|
| [01 · Ethernet](docs/01-LAN-Configuration.md) | Establish local connectivity | ICMP replies and dynamic peer ARP entries |
| [02 · IPv4](docs/02-IPv4-and-Subnetting.md) | Compare /16 and /24 decisions | The same destination timed out and later replied during the mask experiment |
| [03 · Routing](docs/03-Router-Configuration.md) | Configure both IOS interfaces | Connected routes on the practice network and two addressed, active ports on the rebuild |
| [04 · DHCP](docs/04-DHCP-Administration.md) | Automate addressing | Four bindings across two departmental pools |
| [05 · DNS and HTTP](docs/05-DNS-and-Web-Services.md) | Open the intranet from HR | A negative lookup followed by successful browser access after record recreation |

![IOS bindings and address utilization for IT and HR](screenshots/Lab-04/leases-and-pools.png)

*Two automatic leases in each department. The pool counters and the reconstruction assumptions are documented in Lab 04.*

## Troubleshooting highlights

- **Two green links, no connected networks.** Checking the IP column alongside interface state exposed two unnumbered interfaces. Assigning both gateways restored the Layer 3 configuration.
- **One remote PC replied while its neighbor timed out.** Comparing the host mask and ARP mappings explained why a single successful ping was a weak test. The captures leave the precise ARP mechanism open.
- **The server answered but the name failed.** An explicit DNS query returned a negative answer. I tested an alternate name, recreated the record and reopened the site by name.

## Rebuild resources

Start with the [IOS interface configuration](configs/Router-Configuration.txt), then apply the [DHCP configuration](configs/DHCP-Configuration.txt). Both are reconstructions for a fresh simulator topology. The original Packet Tracer project and running configuration exports are unavailable. See the [command guide](docs/Commands.md) for client and device checks.

## Security and lessons learned

A user who cannot open a portal may never reach its sign-in page. I now check addressing, the route, name resolution and the application response before investigating identity or permissions. A working page establishes reachability only. This exercise used plain HTTP and did not enforce access policy between departments.

The skills I practiced include Ethernet troubleshooting, IPv4 subnetting, IOS administration, DHCP lease analysis, DNS diagnostics and incident documentation. The most useful habit was recording both a failed test and a working comparison before changing a setting.

**Next steps** include testing VLANs and trunks, defining interdepartmental ACLs, and comparing allowed and denied traffic. HTTPS and authenticated access would be separate application upgrades.
