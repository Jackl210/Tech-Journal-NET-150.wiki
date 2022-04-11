This page discusses how to enable RIP on a cisco router. 
Below is an excerpt from the in class Lab we did using Packet Tracer. We configured RIP from the CLI. These are the instructions that we used to enable RIP.

1. Configuring RIP involves 
     -Enabling it on the router
     -and, declaring which of the directly connected networks should be advertised
2. Here is the configuration for R2 in our example:
     -From "config" mode type:

`          <router rip>`

     -This will now put you in "router config mode"
     -Then specify the version with

`          <version 2>`

     -And then specify the networks directly connected to Router 2

`          <network 192.168.30.0>`

`          <network 10.10.20.0>`

     -Thats it!
3. Repeat Step 2 for R1 and R3
     -Make sure to update the network statements to specify the correct networks for those routers!

4. If it is working, all PC's should now be able to ping one another

5. Go to R2, exit "config" mode, and type "show ip route".  You should see all of the the networks in the table.

Instructions provided by Jason Reeves - Champlain College