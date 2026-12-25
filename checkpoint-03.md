# Checkpoint 03 · Convergence and endpoint tests

The simulator ran much slower than wall time during this sample. All timestamps below are DC-Baku IOS times. The two previous snapshots remain separate.

| Observation | Result |
| --- | --- |
| BR1-Ganja at 00:59:24 | Both ABRs, 10.255.0.1 and .2, advertised 10.60.60.0. The routing table installed O IA 10.60.60.0/24 [110/21] via 10.250.10.1. No static route added. |
| VLAN 30 before repair | Both switches active. The inter-switch STP path was forwarding. The ATM deny counters exceeded 1,900 on each switch. |
| VLAN 30 after repair | Each switch now permits UDP to 224.0.0.2 port 1985 from only its opposite SVI. The rest of the ATM policy is unchanged. BAK-D2 changed from Active through Speak to Standby. All five groups reported BAK-D1 as active and local standby on D2. |
| DHCP | After OSPF convergence and retry, 18 clients had valid addresses. HQ-GUEST-7 remained unbound. Checked Fa0/1 and Fa0/3 forwarding, redundant Fa0/4 blocked, .1.40.2 helper, server scope and return route. Added two narrowly scoped UDP 67 relay permits and renewed. HQ-GUEST-7 received 10.1.40.105, MAC 0060.3E94.2494. The test did not isolate whether retry or the ACL change resolved it. |
| Address count at 00:59:49 | 19 DHCP and 27 static addresses in 10/8, no APIPA at sample time. |
| B1-STAFF to 10.60.60.20 | First ping 3/4, repeat 4/4. |
| B1-TELLER and B1-ATM to 10.60.60.20 | 4/4 each. |
| B1-GUEST and HQ-GUEST-7 to 10.60.60.20 | Four unreachable responses each. |
| B2-ATM to B1-TELLER and B3-STAFF to 10.1.99.22 | Four unreachable responses each. |
| B3-GUEST nslookup app.training.test | DNS 10.60.60.10 returned 10.60.60.20. |
| B4-STAFF SSH to 10.14.99.1 | Connection refused by remote host. |

The file script debug environment reported an undefined EVENT_MANAGER at save. Terminal outputWritten callbacks still delivered actual PC command output. The file was written and hashed. A fresh reopen and persistence check is still required.
