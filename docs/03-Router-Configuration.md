# 03 · Router configuration and inter-network routing

![Four PCs and two switches linked by a Cisco 1941](../screenshots/Lab-03/routed-topology.png)

*The two-switch practice topology before adding services.*

I used the IOS CLI to address G0/0 and G0/1, enabled both interfaces and set each PC's gateway to the router IP on its own LAN. With both directly attached networks active, the router already knew the paths between them.

![HQ-R1 connected and local routes](../screenshots/Lab-03/connected-routes.png)

*Practice build. C identifies each attached /24. L identifies the router's own /32 address. Traffic to the router itself matches the more specific local route. A default route was unnecessary for these two LANs.*

## Rebuilding independently

I rebuilt the network using 192.168.10.0/24 and 192.168.11.0/24. My first check showed active links with no IPv4 addresses. I applied the gateway addresses, checked both columns of interface state and saved the configuration.

![ROUTER1 with both departmental gateways up and up](../screenshots/Lab-03/rebuilt-interfaces.png)

*G0/0 has 192.168.10.1 and G0/1 has 192.168.11.1. The earlier route table demonstrates the route types. For this build, expect connected entries for 192.168.10.0/24 and 192.168.11.0/24.*

[IOS reconstruction](../configs/Router-Configuration.txt) · [Next · DHCP](04-DHCP-Administration.md)
