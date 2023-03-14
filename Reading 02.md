# **Network scanning with NMAP**

## [What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques/)

+ **Relevance**
    + 
    
+  **Questions**
    + **What is a port?**
        + A port is a virtual connection point for data traffic.
        + Two types : UDP and TCP
        + Each port type has 65,536 ports
        + First 1023 reserved for essential protocols determined by Internet Assigned Numbers Authority (IANA)
        + 1024 to 49151 are for services and applications, they can be semi reserved through IANA
        + The reamining ports are free to use
    + **What does a port scanner send to a port to check the current status?**
        + By default a port scanner sends a TCP half open (Syn scan) for detecting an open port.
    + **When a port scanner sends a request to connect, what are the three possible responses? Describe them.**
        + Open: Data traffic is accepted
        + Closed/Not listening: Not  available for data traffic
        + Filtered/Dropped/Blocked: No response from receiver, Firewall is example of cause for this.
    + **What is the difference between TCP and UDP?**
        + Both are data transfer protocols, but have differences.
        + TCP has error checking, packet verification, and sets up a three way hand shake to confirm sending and receiving of packets.
        + TCP is connection oriented
        + UDP is Connectionless
        + UDP does not have any checking, the data flows and you get what you get. 
        + If a UDP packet is received you'll never get it and you won't know you didn't get it.
    
  
## [Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)
+ **Questions**
    + ****
    + ****
    + ****
    + ****
    
## **Things I want to know more about**
+ What limits the number of ports?
+ Why only ~100K?
+ 
