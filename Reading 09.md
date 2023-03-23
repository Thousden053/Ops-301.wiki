# **Traffic Mirroring**

+ **Relevance**
    + 
## [How to capture network traffic? SPAN vs TAP](https://accedian.com/blog/capture-network-traffic-span-vs-tap/)

+  **Questions**
    + **What are the differences between SPAN and TAP?**
        + SPAN: Port Mirrroring
            + forwards a copy of each packet from one or several ports of a switch to another port (or vlan) where the data capturing device is connected.
            + Can be configured for all packets in the port mirroring or only trans or received packets. 
            + If both are included performance of analysis device will be impact due to having received twice as many packets.
            + inexpensive, flexible (traffice capacity), remotely configurable.
        + TAP: Terminal access point
            + hardware device that can passively capture traffic.
            + used between two specific points.
            + May be the best way if connection is physical cable.
            + No dropped packets, all packets monitored, full visibility.
            + Expensive, not for narrow scope of traffic
    + **What types of network devices can support network traffic mirroring?**
        + routers ,switches, firewalls, other infrastructure devices.
        + 
        
     + **How can network traffic mirroring be used for network security?**
        +  To detect patterns, and types of data flowing through devices.
        + 
     + **Are there any legal or ethical considerations when using network traffic mirroring?**
        + Only device you own or have permission to mirror.
    
## **Things I want to know more about**
+ How can I use this to my advantage.