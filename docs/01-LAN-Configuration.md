# 01 · LAN configuration and Ethernet switching

I connected three PCs to a Catalyst 2960. Before introducing a router I checked the Ethernet links, generated traffic between peers and compared the switch's forwarding table with the client's ARP cache.

![Three active Ethernet links on one switch](../screenshots/Lab-01/ethernet-topology.png)

*The initial layout used a single switch. The first local tests to 192.168.1.11 and 192.168.1.12 each returned four replies.*

## Following a frame

A switch learns the source MAC on the incoming port. My `show mac address-table` output showed dynamic entries on Fa0/1, Fa0/2 and Fa0/3. The client needed a different mapping. ARP resolved the local destination's IP to a MAC before the switch could forward the unicast frame.

![Peer responses and dynamic mappings after the subnet experiment](../screenshots/Lab-01/peer-arp.png)

*Later single-switch test after readdressing PC2 to 192.168.2.12. The cache shows two peers. The early switch and ping results above are transcribed from capture text.*

If a peer fails, start with the cable and port state. Then generate traffic and look for its source MAC on the expected port. Only after those checks would I interpret a missing ARP response as an addressing clue.

[Next · Addressing](02-IPv4-and-Subnetting.md)
