### [← Home](https://github.com/pvs-conext/pvs-forwarding-engine/wiki/)

### Description
This project provides a implementation of a firewall in PvS architecture. When a packet is received by the the firewall, the packet is send to destination based on `forward_table` table. If the source port of the sent packet is a port appearing in `firewall_src` table, the packet is dropped. Something similar happens with packet with a destination port appearing in `firewall_dst` table. 