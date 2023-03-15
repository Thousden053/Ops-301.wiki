# **Network Segmentation**

+ **Relevance**
    + Understanding of networking and how to properly configure them in every way may not be such a big deal or the home user who relies on default settings, but for a small business to a behemoth like Apple, Google, or Meta it is essential. Configuring the network in segments will harden it, and protect data that shouldn't be accessed by the public or even a seperate department within the business.

## [What Is Network Segmentation and Why It Matters?](https://www.comptia.org/blog/security-awareness-training-network-segmentation)

+  **Questions**
    + **In your own words, describe network segmentation.**
        + Network segementation is dividing your network into pieces for data protection.
        + In other words it compartmentalizes the network allowing access to each compartent for users within or those who have permissions to do so from the outside.
    + **Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?**
        + No, a firewall can be penetrated with skill and patience. 
        + Firewall and segmentation should be used to harden your network as much as possible.
        + A hacker might be able to break through one firewall, but when they hit another or realizes they can't access the data they want, maybe they'll just give up.
     + **What is a screened subnet?**
        + It is the public facing address' of a network
        + Where the handshakes between your network, and outside hosts take place.
     + **Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?**
        + Traditional Physical Security.
    
## [CIDR Block Notation Explained in 2 Minutes](https://medium.com/@acropoiesis/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15)

+  **Questions**
    + **What is CIDR notation? a CIDR block?**
        + Cider notation is the /x you see at the end of an ip address. A cidr block is the range of address' that correspond to the notation.
    + **How many octets are found in an IPv4 address?**
        + 4 octets, each containing 8 bits of information or 4 bytes total. 32 bits or 32 individual 1's and/or 0's of data.
    + **Setting binary aside and using the decimal system, what is the range of numbers found in an octet?**
        + 0-255, 0 being an octet of all 0's and 255 being an octet of all 1's.
    + **What does the final digit after the “/” represent in an IPv4 address?**
        + The final digit will allow a reader to know how many bits are used for the network address.
        + This is set by the subnet mask
    + **How many IP addresses are in the CIDR block 10.0.0.0/24?**
        + a /24 corresponds to 24 bits for a network address and to obtain this the subnet mask would be 255.255.255.0
        + This would allocate 2^8 address' or 256. 
        + 10.0.0.0 is the network address, 10.0.0.255 is the broadcast address, and 10.0.0.1 would be used by the router leaving 253 address for host devices.
    
## **Things I want to know more about**
+ How can I use subnetting at home to be more efficient.