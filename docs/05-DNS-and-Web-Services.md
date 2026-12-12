# 05 · DNS and internal web services

I assigned Server0 a fixed address of 192.168.10.5/24 and set its gateway to 192.168.10.1. In Services I enabled DNS, configured an A record and enabled HTTP to serve the Jackson Technologies employee page. The static address keeps the DNS option and web record stable across client lease renewals.

![Server0 DNS service and A record entry](../screenshots/Lab-05/dns-service.png)

*The DNS form shows the intended name and 192.168.10.5. Seeing a record in the editor did not guarantee the resolver would answer the client's query.*

## Test from HR

1. Confirm that PC2 has a 192.168.11.x lease and uses 192.168.10.5 for DNS.
2. Ping 192.168.10.5. Four replies verified IP reachability during the failure.
3. Run `nslookup intranet.company.test`. The expected address is 192.168.10.5. The [failed query](Troubleshooting-Incidents.md) returned a non-existent domain.
4. After recreating the entry, open `http://intranet.company.test` in the simulated browser.

![PC2 opens the Jackson Technologies employee page](../screenshots/Lab-05/employee-intranet.png)

*The browser displays the named site with IT, HR and cybersecurity departments. This is the end-to-end validation. A separate successful lookup transcript was unavailable.*

[Return to project](../README.md)
