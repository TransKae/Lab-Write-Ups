### Q1
In the context of the incident described in the scenario, the attacker initiated their actions by taking advantage of benign network traffic from legitimate machines. Can you identify the specific mistyped query made by the machine with the IP address 192.168.232.162?

Looking at the .pcap file in Wireshark, we can see LLMNR queries from the IP address 192.168.232.162 which misspell the word fileshare as 
#### fileshaare

### Q2 
We are investigating a network security incident. To conduct a thorough investigation, We need to determine the IP address of the rogue machine. What is the IP address of the machine acting as the rogue entity?

We can see the LLMNR Standard query responses are originating from the IPv4 address 
#### 192.168.232.215

### Q3
As part of our investigation, identifying all affected machines is essential. What is the IP address of the second machine that received poisoned responses from the rogue machine?

Looking through the Wireshark packets, we can see that the 192.168.232.215 host is sending session setup requests to 
### 192.168.232.176

### Q4
We suspect that user accounts may have been compromised. To assess this, we must determine the username associated with the compromised account. What is the username of the account that the attacker compromised?

Looking at the same session setup requests, we can see they are attempting to log in as the user cybercactus.local\
#### janesmith

![packet with username 'janesmith'](images/PoisCred_0.png)

### Q5
As part of our investigation, we aim to understand the extent of the attacker's activities. What is the hostname of the machine that the attacker accessed via SMB?

Looking at the session setup response, we can see the NetBIOS Computer Name is listed as 
#### ACCOUNTINGPC

![packet information containing device host name](images/PoisCred_1.png)

