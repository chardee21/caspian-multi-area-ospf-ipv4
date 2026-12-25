# Reload and packet diagnostics

Packet Tracer 9.0.0, 25 December 2026. These are observations in the reopened candidate after applying the HQ fix in memory. Automatic restoration on the next file open remains unverified.

## What failed

On reopening, HQ-ATM-5 reached B1-TELLER (10.11.20.10) with two replies, then four. BAK-D1 reported VLAN 30 up/up with no inbound access list. The GUI command output for the SVI remained unreliable even after binding, so test the traffic itself. Branch guest isolation was still effective. The original on-screen dropped packet cannot be identified uniquely. Scenario 0 had no visible user PDU entries during the later Realtime inspection. No prior drop is attributed to ARP without a packet trace.

## What changed

Both BAK-D1 and BAK-D2 received inbound STAFF on VLANs 10 and 20, ATM-HSRP on VLAN 30 and HQ-GUEST on VLAN 40. RestoreHQ is a lab-only File Script Module to repeat this operation using the simulated switch CLI. A direct console trial returned applied for both switches. That status indicates command dispatch. Verify the packet behavior again after opening. Wait for convergence before testing.

All 19 staff and guest workstations received 10/8 addresses when renewed. B1-STAFF learned its gateway 10.11.10.1 at 0060.5c39.4e03 dynamically. DHCP leases can change. HQ-GUEST-7 received 10.1.40.100 in this run.

## Realtime packet checks

Each trial sent four ICMP echo requests per source. The [30-flow table](post-repair-pings.csv) records the observed reply or explicit unreachable counts. Rounds 1, 3 and 4 each returned 108 of 108 permitted echoes and 12 of 12 expected unreachable messages. The intermediate round 2 was not cleanly captured. Several sources showed three replies when sampled, and the B1-STAFF buffer was reused for ARP. No zero-loss claim is made for round 2. In rounds 3 and 4 combined, 216 of 216 permitted echoes returned. The 24 intentional denials are separate.

HQ-STAFF-1 to 10.1.99.22 and B2-ATM to 10.11.20.10 also returned four unreachable messages each in a separate policy check. Do not remove these restrictions to increase the ping success rate.
