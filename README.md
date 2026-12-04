# Home network VLAN plan

A working document from 3 December 2026, written while segmenting a home network: eight guest
Wi-Fi VLANs, four wired PoE cameras, two Synology servers, Netgear core and access switches, and
an ISP gateway put into bridge mode.

It records what the network looked like, what was proposed, and what was actually done — including
the things that did not work, which is most of the value: a wired-only SDN profile that never
builds, reservations that never render for one particular network, and switch port labels that
were wrong for years.

The companion design sketch — the case for replacing the router with OPNsense — is at
<https://github.com/comiclandapp/opnsense-network-design>.

## Redacted before publication

- The public WAN address and its gateway.
- One device serial number.

Internal subnets, VLAN IDs and device roles are kept, because they are the subject. No
credentials, and no MAC addresses beyond what a subnet plan needs.
