CONTINUED FROM 11a

In order for devices from multiple VLANs to Ping each other, they need a router. To configure the router, follow the instructions below: 

_** These instructions are an edited excerpt from the lab instructions provided to us by our professor, Jason Reeves.**_

On (insert name here 3) Switch Only:
     Go to Config Tab Fast Ethernet0/4 and change to Trunk

Then click CLI tab

If not already in "config-interface" mode for Interface FastEthernet0/4 enter it by typing

     <config terminal>

     <interface FastEthernet0/4>

Then type the following

     <switchport trunk native vlan 10>

     <switchport nonegotiate>

     <exit>

Connect FastEthernet0/0 on Router to FastEthernet0/4 on (insert name here 3) Switch using a straight-through cable