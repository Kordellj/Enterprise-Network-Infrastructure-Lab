# 04 · DHCP administration

I configured a separate pool for each directly connected LAN. Each pool provides a /24 address and local default gateway. Both departments use 192.168.10.5 for DNS in the services phase.

![HQ-R1 save confirmation, bindings and pool counters](../screenshots/Lab-04/leases-and-pools.png)

*IOS shows a successful save and automatic leases for 192.168.10.10, 192.168.10.11, 192.168.11.10 and 192.168.11.11. Both pools report two leased, two excluded and 254 total addresses.*

## Checking the exchange

I used Simulation mode to follow DHCP. A client broadcasts **Discover**, the server sends an **Offer**, the client sends a **Request** for the selected address and the server returns an **Acknowledgment**. The router serves each segment locally. The capture above shows the resulting leases. No DORA event capture is included.

To retest in Packet Tracer, select DHCP on the PC, release and renew its lease, then compare `ipconfig /all` with the binding. Confirm the local gateway and DNS option separately. A lease alone cannot verify either option.

## Exclusions and reproducibility

The [reconstruction](../configs/DHCP-Configuration.txt) reserves .1 through .9 on each LAN following the lab notes. That protects the gateways and the IT server. The captured counters show two exclusions per pool. Neither those counters nor the first observed lease proves the exact ranges entered. Check the running configuration before treating the ranges as historical fact.

[Next · DNS and HTTP](05-DNS-and-Web-Services.md)
