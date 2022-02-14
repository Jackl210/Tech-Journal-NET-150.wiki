In this lab:

In this lab we worked with some IP addressing and Subnet identification, and learned about the ways an IP is made up and what the parts of the IP are.

To convert a single octet (that's 8 numbers) into binary, use the tool located HERE or factor out the powers of 2. For every factor you can take out, place a 1 in the proper location in the binary number (00000000). EX. 255 = 11111111, 132 = 10000100. 

Using the subnet mask, you can find the Network ID and the Host ID of the IP address. The network ID is the part of the IP that corresponds to the part of the SUBNET MASK that has 1s in binary. This is confusing so just read the example ->

----------------------------------------------------------------------------------------------------------------------------------------------------

IF:          IP = 184.172.18.9
AND:     SUBNET = 255.255.255.0

THEN NETWORK ID = 184.172.18.0
AND:    HOST ID = 0.0.0.9

----------------------------------------------------------------------------------------------------------------------------------------------------

IF:          IP = 102.104.180.99
AND:     SUBNET = 255.255.0.0

THEN NETWORK ID = 102.104.0.0
AND:    HOST ID = 0.0.180.99

ETC. 


To create a subnet ID: 

First, determine the amount of systems that the network needs to have on it.
Second, determine how big the network ID needs to be.
Third, determine the required bits for the Host ID
Fourth, determine the bits that fall in the middle of the Network and Host IDs. 
These bits that fall in the middle are what we use to make the Subnet ID. 