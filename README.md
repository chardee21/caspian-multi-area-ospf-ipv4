# Caspian | Multi-area IPv4 routing lab

**Cisco Packet Tracer 9.0.0 | RC05 tested after reopening** This fictional banking network connects a Baku campus to eight branches, a primary data center and a recovery site. The 74 devices use 90 links. No real bank infrastructure or accounts are involved.

![Logical workspace exported from Cisco Packet Tracer](OSPF-logical.png)

[Fresh-open test notes](rc05-checks.md) and [30 measured paths](reopened-flows.csv) document the final runs. DHCP retry and transient loss were observed during testing. The last two rounds returned all 216 permitted echoes and 24 expected rejections.

## Walk through the lab

1. Open Caspian-OSPF-IPv4.pkt in Packet Tracer. The embedded File Script Module prompts for Get Network Info, Change Network Info and Simulation Mode. Review the prompt before proceeding. The first reload exposed missing HQ SVI policy bindings. Review [RC05 checks](rc05-checks.md) and [reload diagnostics](reload-diagnostics.md) and repeat the checks after the RestoreHQ module runs. RC05 was reopened and tested successfully for automatic HQ ACL restoration. After convergence check ipconfig on HQ-GUEST-7. If it has a 169.254 address, run ipconfig /release then ipconfig /renew and retry the renewal if necessary.
2. Use Realtime and zoom into a site. The central legends summarize repeated WAN and LAN port patterns. Look up individual interfaces in [addresses.csv](addresses.csv) and both cable ends in [checkpoint-links.csv](checkpoint-links.csv). DHCP labels record one sample and may change after renewal.
3. Wait for convergence using the simulated clock. At BR1-Ganja, run **show ip ospf neighbor** and **show ip route ospf**. Expect two FULL adjacencies and a route to 10.60.60.0/24 via 10.250.10.1. Check **show standby brief** on BAK-D1 and D2. Each of the five VLANs should have a single active gateway.
4. In Desktop > Command Prompt on B6-STAFF, renew with **ipconfig /renew**. Then compare B1-STAFF and B1-GUEST pings to 10.60.60.20. Guest DNS resolution should work even when application pings fail. From HQ-IT-ADMIN-2 run **ssh -l operator 10.11.99.1**. Use only the disposable lab values in the router template.
5. On a working copy, reproduce the [DR failover exercise](DR-interarea-failover.md). Shut Gi0/0 at DR-Ganja, wait for SPF, check the route and ping 10.11.99.1. Restore Gi0/0 with **no shutdown** and confirm the preferred path returns.

## Observations and scope

[Tests](tests.csv) records actual observations before reopening. The failover row covers the initial four-device stage. It does not establish full-load recovery time. [Troubleshooting notes](checkpoint-03.md) cover routing convergence, the HSRP peer exception and DHCP retries. Simulated time advanced much more slowly than wall time. The debug console reported an undefined EVENT_MANAGER during save. PC command output callbacks still worked. The simulator omitted some SVI bindings from show running-config. RestoreHQ.js reapplies these in the two simulated distribution switch consoles on load. The fresh-open ATM rejection was confirmed.

The [28 IOS files](configs/) are reconstruction templates for fresh devices. They include explicit LAN passive commands as design intent. Verify BR1 and DR in particular, where the original passive default command had simulator issues. Generate keys only on a fresh device. The 1024-bit RSA setting and shared local credentials are for isolated simulation only. VTY uses SSHv2 and ACL 15. RADIUS, DHCP snooping, DAI and IP Source Guard were not deployed here. HTTPS application sessions remain untested. The PNG is a Packet Tracer logical export. Read the full-size file for labels.




