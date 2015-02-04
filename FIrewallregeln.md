## Chain Forward
* invalid -> drop
* related oder established -> allow
* VPN1 zu VPN1 -> drop
* br-fftr zu VPN -> allow
* Rest: drop

## Chain Input
* invalid -> drop
* related oder established -> allow
* eth0 tcp/udp10000 (radvd)und tcp22 (ssh) allow
* br-fftr allow all for now

## Chain Output
* invalid -> drop
* allow all for now....

