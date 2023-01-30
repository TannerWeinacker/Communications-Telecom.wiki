# Create sub-interfaces
* int fa0/0.5
* encapsulation dot1Q 5
* ip address 192.168.5.1 255.255.255.0
* int fa0/0.20
* encapsulation dot1Q 20
* ip address 192.168.20.1 255.255.255.0
# Create DHCP Pools
* ip dhcp pool VOICE
* network 192.168.5.0 255.255.255.0
* default-router 192.168.5.1
* option 150 ip 192.168.5.1
*ip dhcp pool DATA
* network 192.168.20.0 255.255.255.0
* default-router 192.168.20.1
* option 150 ip 192.168.5.1
* ip dhcp excluded-address 192.168.5.1 192.168.5.10
* ip dhcp excluded-address 192.168.20.1 192.168.20.10
# Set up Telephony Services
* telephony-service
* max-ephone 10
* max-dn 10
* ip source-address 192.168.5.1 port 2000
* auto assign 1 to 10
* ephone-dn 1
* number 2010
* ephone-dn 2
* number 2020
* ephone-dn 3
* number 2030  
Make sure FA0/0 interface is ON
## II. Configure Branch Switch

Define VLAN 5 for VOICE, and VLAN 20 for DATA  
Make FastEthernet 0/1 a Trunk port - and connect to Fa0/0 on Router  
For port range 0/2-6  
* switchport mode access
* switchport access vlan 20
* switchport voice vlan 5
* spanning-tree portfast
## III. Connect Phones and PC's

Connect phones' "switch" port to Branch Switch port fa0/2-4  
Add some PC's to and connect to "PC" port on phone  
If all works well - you should have 192.168.5.x address on phones and 192.168.20.x addresses on PC's  
Brach phones should be able to call each other  
## IV. Connect HQ and Branch Networks  

Add a crossover cable link (dotted line) between FA0/1 on HQ and Branch  
Assign IP's to those interfaces on the 192.168.100.0/24 network  
* HQ 192.168.100.1
* Branch 192.168.100.2  
Add static Routes so HQ knows about Branch networks and vice versa  
NOTE: If you want, can set up OSPF between HQ and Branch Routers - or use static...   
e.g.on HQ would have:  
`ip route 192.168.5.0 255.255.255.0 192.168.100.2`  
`ip route 192.168.20.0 255.255.255.0 192.168.100.2`  
add the proper routes on Branch  
PC's between HQ and branch should be able to Ping  
## V. Set up Dial Peering so that calls can be made between both sites

dial-peer is like an "ip route" statement but for VOIP  
On HQ Router - we set up a peer with Branch  
dial-peer voice 1 voip   
destination-pattern  2...   (the period is a wildcard means that extensions on the remote peer start with 2xxx)  
session target ipv4:192.168.100.2  (next hop to send any calls with 2xxx extension)   
Configure Branch Router to peer with HQ Router for 1xxx extensions  
If works, HQ phones can call Branch phones  