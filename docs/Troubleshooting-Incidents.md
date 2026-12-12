# Troubleshooting incidents

These incidents span multiple builds. Impact describes what a simulated user would experience. Where a before-and-after pair is missing, the retest is identified separately.

## 1 · A mask changed the forwarding decision

**Symptom and impact.** A local peer replied while 192.168.2.12 timed out. During routing practice PC0 still had a /16 mask. A workstation could lose access to the other LAN even though its Ethernet link worked.

**Investigation.** I compared the address and mask with `ipconfig`, pinged both remote PCs and used `tracert 192.168.2.12`. Under /16, PC0 classified the remote host as local. Under /24 it needed its gateway.

![PC0 reaches one remote host while another times out](../screenshots/Troubleshooting/split-results.png)

*192.168.2.13 replied while 192.168.2.12 timed out. The trace does not establish the exact drop point.*

**Correction and validation.** I standardized the routed practice PCs on /24 and used 192.168.1.1 or 192.168.2.1 on the corresponding LAN. The [PC2 settings](02-IPv4-and-Subnetting.md) document one side. A full retest should include both directions and both hosts. I learned to calculate the destination network on each endpoint before assuming a router fault.

## 2 · A client used the wrong next hop

![PC2 with the incorrect gateway ending in .3](../screenshots/Troubleshooting/pc2-gateway.png)

*During the rebuild PC2 was 192.168.11.2/24 with gateway 192.168.11.3. The router interface was 192.168.11.1.*

**Impact and diagnosis.** Local communication could succeed while requests to IT failed. I compared the PC configuration with `show ip interface brief`. The gateway mismatch is visible. The capture does not isolate a particular packet loss to this setting.

**Remediation and validation.** The HR design uses 192.168.11.1 as the DHCP default router. Verify the renewed value with `ipconfig /all`, ping the gateway and then the IT server. The later PC2 server test succeeded. A corrected lease-options screen was unavailable. A valid address in the right subnet can still be the wrong next hop.

## 3 · Active ports without connected routes

![Unassigned ports with up status and an empty route table](../screenshots/Troubleshooting/unassigned-interfaces.png)

*Both interfaces were up/up. Neither had an IP address. The route table listed no attached prefixes.*

**Impact and diagnosis.** Neither LAN had a usable IPv4 gateway. I compared `show ip interface brief`, `show ip route` and `show arp`. The missing interface addresses explain the missing connected networks. An empty ARP table by itself would not explain them.

**Remediation and validation.** I assigned the two /24 gateway addresses. The [rebuilt interface output](03-Router-Configuration.md) confirms both addresses and active protocols. The later cross-subnet server ping verified forwarding. The lesson was to check IP assignment separately from link state before adding routes.

## 4 · One destination had a different ARP mapping

![Client cache with shared gateway MAC and separate peer MAC](../screenshots/Troubleshooting/arp-comparison.png)

*192.168.1.1, 192.168.2.1 and 192.168.2.13 shared a MAC. The entry for 192.168.2.12 was different.*

**Impact and investigation.** A single successful test could hide another unreachable workstation. I compared `arp -a` with the ping results and the earlier shared LAN. A cached peer mapping could have survived a topology change. Proxy ARP could also explain a router answering for another destination. Neither mechanism was confirmed by a captured ARP exchange.

**Remediation and validation.** Correct the mask first. For a controlled retest, clear the PC cache with `arp -d`, repeat the two pings and compare the regenerated mappings with `show arp` on the router. With /24 configured, the client should resolve its gateway for remote traffic. No clean-cache trace survives. I would capture the ARP reply before attributing the result to Proxy ARP.

## 5 · The DNS server returned NXDOMAIN

![Successful server ping and negative name lookup on PC2](../screenshots/Troubleshooting/dns-nxdomain.png)

*Four replies from 192.168.10.5, followed by failed hostname tests and a non-existent domain response from that resolver.*

**Impact and diagnosis.** HR could reach the server by IP but could not open the named intranet. I ran `ping intranet.company.test` and `nslookup intranet.company.test`. The resolver answered, so this was a negative DNS response rather than a timeout. I tested an alternate record, `test.com`, inside the simulator to compare lookup behavior. No alternate-result capture is available.

**Remediation and validation.** I removed and recreated the intended A record pointing to 192.168.10.5. [PC2 then loaded the intranet by name](05-DNS-and-Web-Services.md). An unintended space or mismatched record name was plausible, but the original record text was not independently preserved. I could verify the fix without claiming the precise character that caused the failure.

[Return to project](../README.md)
