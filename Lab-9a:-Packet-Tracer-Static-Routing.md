In this lab: 

In this lab we learned how to do static routing on cisco gear in Packet Tracer. 

TO ENTER A STATIC ROUTE THROUGH THE CLI:

ON ROUTER 1:

Enter (config) mode by typing "enable" or "exit" depending where you are
Type "config terminal" to enter the routing terminal
Type the following: 
     (config)#ip route <Network address of subnet 2 on router 1> <Subnet mask of subnet 2 on router 1> <ip of router-only network>
     (config)#ip route <Network address of subnet 1 on router 1> <Subnet mask of subnet 1 on router 1> <ip of router-only network>

ON ROUTER 2+: Repeat the process above using the subnets on Router 1, which will make sure that each router knows how to reach the other router's networks. 