# 02 · IPv4 addressing and subnetting

I changed PC2 from 192.168.1.12 to 192.168.2.12 and compared the result from 192.168.1.10. The prefix length counts network bits. The remaining bits identify hosts within the prefix.

| Mask on PC0 | Local network | Broadcast | Decision for 192.168.2.12 |
|---|---|---|---|
| /16 · 255.255.0.0 | 192.168.0.0 | 192.168.255.255 | ARP for PC2 |
| /24 · 255.255.255.0 | 192.168.1.0 | 192.168.1.255 | Send to a gateway |

![Local success, four timeouts and a later reply](../screenshots/Lab-02/ping-comparison.png)

*The first test to 192.168.2.12 lost all four packets. The repeat shows a reply. The terminal alone does not show the intervening mask change.*

On the shared switch, matching /16 masks allowed direct delivery. After separating the LANs I used /24 on both sides. A host left at /16 could still ARP locally for a device beyond the router. The return path depends on the other host's decision too.

![PC2 on the practice 192.168.2.0 network](../screenshots/Lab-02/pc2-static.png)

*Routed practice stage. PC2 uses /24 and 192.168.2.1. The departmental build uses a different address plan.*

[Next · Routing](03-Router-Configuration.md)
