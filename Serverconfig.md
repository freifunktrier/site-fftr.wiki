Batman-ADV:
<hexa-> wir beziehen das von der original webseite
<hexa-> http://www.open-mesh.org/projects/open-mesh/wiki/Download
<hexa-> und bauen das in /usr/src und make installen das auch
<hexa-> sind ja nur ein .ko, und ein binary (für batctl)
muss bei Kernelupdate irgendwie mitgezogen werden

Crontabs:
<ranlvor> */5 * * * *   /root/bin/autoupdate_fastd_keys.sh > /dev/null 2>&1
<ranlvor> */5 * * * *   /home/dhcpstatic/updateStatics.sh > /dev/null 2>&1 


ikeine-ahnung@draco:~$ ifconfig
br-fftr   Link encap:Ethernet  HWaddr de:3c:54:ca:72:60  
          inet addr:10.172.0.11  Bcast:10.172.255.255  Mask:255.255.0.0
          inet6 addr: fdca:ffee:fc0f::11/64 Scope:Global
          inet6 addr: fe80::dc3c:54ff:feca:7260/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:10 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:0 (0.0 B)  TX bytes:896 (896.0 B)
 
eth0      Link encap:Ethernet  HWaddr 52:54:00:ab:9b:10  
          inet addr:192.168.101.50  Bcast:192.168.101.51  Mask:255.255.255.252
          inet6 addr: 2a01:4f8:201:4108:84::2/80 Scope:Global
          inet6 addr: fe80::5054:ff:feab:9b10/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:187571 errors:0 dropped:0 overruns:0 frame:0
          TX packets:4838 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:27131755 (27.1 MB)  TX bytes:811489 (811.4 KB)
 
lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:12312 errors:0 dropped:0 overruns:0 frame:0
          TX packets:12312 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:650165 (650.1 KB)  TX bytes:650165 (650.1 KB)


apt-get install batctl fastd bridge-utils git isc-dhcp-server radvd openvpn iptables-persistent dnsmasq tinc bird bird6 
batman-adv Version muss bei Firmware und Server übereinsteimmen. 2013.4 ist nicht upgradefähig, also sollten wir mit 2014.4 direkt starten.



nano /etc/ssh/sshd_config 
eintragen:
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes