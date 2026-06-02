### The Brief
A suspicious file was identified on a company web server, raising alarms within the intranet. The Development team flagged the anomaly, suspecting potential malicious activity. To address the issue, the network team captured critical network traffic and prepared a PCAP file for review.
Your task is to analyze the provided PCAP file to uncover how the file appeared and determine the extent of any unauthorized activity.

### Q1
Identifying the geographical origin of the attack facilitates the implementation of geo-blocking measures and the analysis of threat intelligence. From which city did the attack originate?

This is very simple; looking in Wireshark, there are only 2 IPv4 addresses in the source and destination fields. We can look at one where the source port is 80 and the destination is another port, and look at the destination IP address as port 80 is the HTTP port on the server. This IP is 117.11.88.124 and using an IP lookup website such as https://www.iplocation.net/ip-lookup we can see the city is
#### Tianjin

### Q2
Knowing the attacker's User-Agent assists in creating robust filtering rules. What's the attacker's Full User-Agent?

The answer to this can be found using NetworkMiner; looking at the 2 hosts listed in the .pcap file, we can see 117.11.88.124 again and look at the host details for it, which shows the following Web Browser User-Agent
#### Mozilla/5.0 (X11; Linux x86_64; rv:109.0) Gecko/20100101 Firefox/115.0


### Q3
We need to determine if any vulnerabilities were exploited. What is the name of the malicious web shell that was successfully uploaded?

Also in NetworkMiner, this time under the files tab, we can see a list of all files which were captured in this .pcap file. All but one file looks suspicious which is 
#### image.jpg.php

### Q4 
Identifying the directory where uploaded files are stored is crucial for locating the vulnerable page and removing any malicious files. Which directory is used by the website to store the uploaded files?

Following the HTTP Stream, we can see the malicious .php file under the directory
#### /reviews/uploads/

### Q5
Which port, opened on the attacker's machine, was targeted by the malicious web shell for establishing unauthorized outbound communication?

Looking at the contents of php reverse shell, we can see that the communicating ports were 54448 on the server and on the attacker's machine,
#### 8080

### Q6 
Recognizing the significance of compromised data helps prioritize incident response actions. Which file was the attacker attempting to exfiltrate?

Under a HTTP POST Packet, we can see that there is a request to grab the contents of the file /etc/
#### passwd