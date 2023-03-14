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
    + **List and describe the ports used for the following:**
        + Telnet: 
            + TCP Port 23
            + connects to remote console.
            + No encyrption "In the clear"
            + All info sent as plain text.
        + SSH: Secure Shell
            + TCP port 22
            + Encrypted Telnet
        + DNS: Domain Name System
            + UDP port 53
            + Converts Universal resourse link (URL) to designated IP address
        + SMTP: Simple Mail Transfer Protocol (outbound email)
            + TCP/25 (Plain Text)
            + TCP/587 (Tranport Layer Security (TLS) encrypted)
        + POP3: Post Office Protcolv3 (Inbound email)
            + tcp/110 (plain text)
            + tcp/995 (encyrpted with TLS)
            + No management of multiple cients
        + IMAP: Internet Message Access Protocolv4
            + tcp/143 (plain text)
            + tcp/993 (encrypted with TLS)
            + Supports multiple client management 
                + Delete from one device will delete from all.
        + SFTP: Secure File Transfer Protocol
            + TCP port 22
            + Uses SSH for encryption
        + FTP: File Transfer Protocol
            + TCP port 20
                + transferring file
            + TCP port 21
                + Control process that communicates what file to send
        + TFTP: Trivial File Transfer Protocol
            + UDP port 69
            + practically obsolote
        + DHCP: Dynamic Host Configuration Protocol
            + UDP/67
            + UDP/68
            + Standard incorporation in router
            + Auto assign IP address to devices
            + Each DHCP server has pool of IP address that are associated with a lease time
             + Lease time expires typically in 24 hours if not renewed
             + IP address can be reserved if configured to assign specific IP address to device
        + HTTP: Hyper Text Transfer Protocol
            + TCP/80
            + Web server communication
        + HTTPS: HTTP Secure
            + TCP/443
            + Encrypted HTTP
        + RDP: Remote Desktop Protocol
            + TCP/3389
        + Ping
            + Is not associated with TCP or UDP
    
## **Things I want to know more about**
+ What limits the number of ports?
+ Why only ~100K?
+ 
