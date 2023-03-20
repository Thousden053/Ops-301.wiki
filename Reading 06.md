# **Network Address Translation**

+ **Relevance**
    + NAT was a huge step in networking because it found a solution to the IPv4 address limit.
    
## [Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)

+  **Questions**
    + **What is the main purpose for implementing NAT on a network?**
        + To exceed the 4.2 billion ip address limit
        + NAT allows the assigning of private id address' and converts them at the router to a single public IP
    + **At what layer of the OSI model does NAT happen?**
        + Layer 3 because it occurs at the router
        + 
        
     + **What happens to packets when NAT runs out of addresses in the pool of available IPs?**
        +  They are dropped and an ICMP unreachable message is sent
        + 
     + **What disadvantage does using NAT pose for routers?**
        + It makes tunneling like IPsec difficult because of the conversion of IP address'
    

## **Things I want to know more about**
+ 