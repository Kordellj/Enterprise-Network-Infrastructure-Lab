# Network architecture

![Logical network showing the router interfaces, switches, server and clients](../assets/network.png)

*Final logical design reconstructed from the lab. Each router port serves one physical LAN.*

## What happens when HR opens the site?

1. An HR client such as 192.168.11.10 receives a /24 mask, router 192.168.11.1 and resolver 192.168.10.5.
2. The client compares its prefix to the resolver's. They differ, so the client resolves the HR gateway's MAC address with ARP and sends the DNS packet to that next hop.
3. The HR switch forwards the frame to G0/1. The router selects 192.168.10.0/24 through G0/0 and builds a new Ethernet frame for the server.
4. The server sends its reply through 192.168.10.1. The A record points to the same host, so the browser can open a separate TCP connection to port 80 using the same routed path.

This is the expected forwarding sequence. The captures document endpoints and router state rather than every packet.

## Addressing history

| Stage | Addresses | Purpose |
|---|---|---|
| Single switch | 192.168.1.10, .1.11 and .2.12 within 192.168.0.0/16 during comparison | Change the local delivery decision |
| HQ-R1 practice | 192.168.1.0/24 and 192.168.2.0/24 | Route through .1 on each side |
| Independent rebuild and services | 192.168.10.0/24 and 192.168.11.0/24 | Serve IT and HR |

The rebuild CLI shows ROUTER1. The lease capture shows HQ-R1 with the departmental addresses. These are snapshots from different stages. Interface addresses and pool networks identify the design more reliably than the prompt.

## Reproduction checklist

Connect two PCs per 2960 and one switch per 1941 interface using copper straight-through links. Attach Server0 to the IT switch. Apply the [router](../configs/Router-Configuration.txt) and [pool](../configs/DHCP-Configuration.txt) examples, accepting each save prompt. Configure [Server0](05-DNS-and-Web-Services.md) and select DHCP on each client. Test each gateway before testing the server IP, name and page from both LANs.

[Return to project](../README.md)
