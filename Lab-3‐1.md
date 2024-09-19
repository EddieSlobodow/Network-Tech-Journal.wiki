The purpose of this lab was to create and understand ARP pings on linux and LAN networks.<br>
I had to use the command: sudo apt-get install arping<br>
in order to get ARP pings to work and then: sudo arping (ipaddress)<br>
in order to ping a neighbor computer. Figuring this out was frustrating and took some googling.<br>
I had to use:  ip -s -s neigh flush all<br>
in order to clear my arp cache. This wasn't very difficult.<br>
My computer is on widows 11 so I'm not sure if I'm going to be able to get wireshark setup without using the vm.
