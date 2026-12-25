# DR-Ganja to BR1-Ganja | Live inter-area failover

Manual transcription from Cisco Packet Tracer 9.0.0. Only BAK-C1, BAK-C2, DR-Ganja and BR1-Ganja were staged at this point. Area 70 learned the Area 10 management prefix as O IA. The destination was a router gateway, not a client.

| State | Prefix | Next hop | Interface | AD / cost | Ping 10.11.99.1 | RTT min/avg/max ms |
|---|---|---|---|---|---|---|
| Primary | 10.11.99.0/24 | 10.250.28.1 | Gi0/0 | 110/21 | 5/5 | 0/0/0 |
| Primary shut, after convergence | 10.11.99.0/24 | 10.250.29.1 | Gi0/1 | 110/76 | 5/5 | 0/72/291 |
| Primary restored, after convergence | 10.11.99.0/24 | 10.250.28.1 | Gi0/0 | 110/21 | 5/5 | 0/16/74 |

During staging Gi0/1 reported OSPF area mismatch while the secondary core was still switching at layer 2. After BAK-C2 received routed ports and OSPF, the secondary neighbor 10.255.0.2 reached FULL at simulated 00:07:41. On DR-Ganja Gi0/0 shutdown dropped neighbor 10.255.0.1 at 00:08:07. The first route sample still showed the original path. A subsequent show ip route ospf showed the alternate. After no shutdown the primary adjacency reached FULL at 00:09:22 and the preferred path returned after SPF recalculation.

Tests sampled the stable paths and did not measure packet loss during convergence. These checks do not replace the separate BR1 shutdown or end-host acceptance cases.
