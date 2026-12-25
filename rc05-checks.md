# RC04 reload and RC05 correction

The initial file reopened after the user accepted the three Cisco IPC privileges. RestoreHQ was present in the editor, but the engine reported an undefined hqStatus. HQ-ATM-5 received 3 of 4 replies from 10.11.20.10, then 4 of 4. This violates the ATM policy. Do not use RC04 as a final build.

After renewing the 19 clients, every renewal output contained a private 10.x address. From HQ-IT-ADMIN-2 the simulated operator authenticated to BR1-Ganja over SSH and ran show ip ospf neighbor.

    Neighbor ID   State       Address
    10.255.0.1    FULL/BDR    10.250.10.1
    10.255.0.2    FULL/BDR    10.250.11.1

B4-STAFF received a remote refusal for SSH to 10.14.99.1. HQ-TELLER-4 received a remote refusal for Telnet to 10.1.99.2. Both were expected.

Renaming the existing module source from RestoreHQ to RestoreHQ.js and using Run File in the Cisco editor set hqStatus to applied for BAK-D1 and BAK-D2. The extension is the only source change. A manual Run File test does not prove automatic execution on reload.

After manual Run File, two completed consecutive rounds each produced 108 expected echo replies and 12 explicit unreachable responses on the same 30 paths as post-repair-pings.csv. For HQ-ATM-5 the rejecting gateway was 10.1.30.2. B1-STAFF reported zero loss and 1/32/91 ms min/average/max in the last round. HQ-STAFF-1 separately received four unreachable responses for 10.1.99.22. Earlier timer-based samples included incomplete counts and are excluded. EVENT_MANAGER remained undefined during save.

## Fresh RC05 open

The user accepted the Cisco prompt. Before any manual Run File or configuration command the diagnostic console returned {"BAK-D1":"applied","BAK-D2":"applied"}. HQ-ATM-5 received unreachable messages from 10.1.30.2 for 10.11.20.10, with zero echo replies. The file script restored enforcement automatically. The debug save warning still appeared. A status string alone is insufficient, so check the packet behavior on every load.

HQ-IT-ADMIN-2 authenticated over SSH to 10.11.99.1. BR1-Ganja returned both 10.255.0.1 and 10.255.0.2 FULL/BDR. B4-STAFF SSH to 10.14.99.1 received a remote refusal. HQ-TELLER-4 Telnet to 10.1.99.2 timed out. The B1-STAFF ARP entry for 10.11.10.1 was dynamic at 0060.5c39.4e03.

18 of 19 renewals initially showed 10/8 addresses. HQ-GUEST-7 showed APIPA 169.254.36.151. After release and further renewals, the workstation received 10.1.40.110/24, mask 255.255.255.0, gateway 10.1.40.1, DNS 10.60.60.10. Both gateways agreed on VLAN 40 with D1 active and D2 standby. D1 counted eight DHCP permit matches. DC-Baku had a return route via 10.250.26.1 at cost 21. No policy was relaxed. Do not count the APIPA timeouts as policy denials.

Two warmed samples returned all 108 permitted echoes each. A subsequent sample included B8-ATM at 3/4. A later clean result cannot guarantee zero loss under every simulator load.

### Final two fresh-open rounds after DHCP recovery

The first full burst after renewal still showed some 3/4 results. The following two rounds returned 108 of 108 allowed echoes each. The first used simultaneous starts and the next used groups of five spaced by 2.2 seconds. The same three negative checks returned four explicit unreachables each per round. No command was outstanding at the last sample. HQ-GUEST-7 received an unreachable from 10.1.40.2 after obtaining a valid lease. This distinguishes rejection from the earlier APIPA timeout. The separate HQ-STAFF-1 attempt to reach 10.1.99.22 was also rejected. These results describe measured samples only.
