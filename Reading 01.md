# **Network Traffic Analysis with Wireshark**

[Layers of OSI Model](https://www.geeksforgeeks.org/layers-of-osi-model/)

+ **Relevance**
    + For any IT professional knowing the process of data transfer from one host to another is vital in every day work. Without proper knowledge of data how can one know where to look or what they're looking at when they find it. The OSI reference model explains in detail what takes place at each layer.

+  **Questions**

    + **What does “OSI” stand for?**
        + Open Systems Interconnection

    + **List the 7 layers of the OSI model and what each one is responsible for.**
        + Application 
            + Responsible for production and accessing of data.
        + Presentation
            + Responsible for reconstructing of data for use in application layer.
            + Encryption, Translation, Compression.
        + Session
            + Resposible for establishing connections, sycning data, and controls dialog (half or full duplex)
            +  
        + Transport
            + Heart of the OSI model
            + Responsible for connecting hardware layers to software layers of the OSI model
            + Ensures correct port address of data known as service point address.
            + consturcts and deconstructs segments for recieving or sending.
            + Two methods of transport service: Connection oriented and Connectionless. Secure or Fast data respectivley.
        + Network
            + Responsible for logical addressing of data.
            + Routers recieve frames and encapsulate them into Packets.
            + A logical address or IP Address of both sender and receiver is included in the header to determine correct transportation.
            + Finds the shortest distance or "hop count" to destination of data.
        + Data link
            +  Responsible for error free transfer of data between layer 2 devices.
                + Switch and Bridges
            + Has two sublayers: MAC and LLC
                + MAC: establishes physical address' for all devices on the network.
                    + Uses this address to send an Address Resolution Protocol (ARP) message to determine reciever of intended messages before they are sent.
            + Framing: sends data as "frames", data is framed and mac address of sender and/or receiver is included in the header of these frames.
            + Error Control:
                + Coordinates acknowlodgement of recieved data, and sends an error when something is missing. Data has to be placed back exactly as it was stripped down. 
            + Flow control:
                + Coordinates amount of data sent between hosts before an acknowlodgement is sent. This is also known as window size which can be changed, typically 1 or 3 at a time.
        + Physical
            + Responsible for the physical connection of devices in any network. 
            + Transmission of bits on wire: Either half or full duplex (Half duplex is two way, but one direction at a time. Full Duplex is the same but both directions simultaneously.)
            + Bit Rate Control: bits per second
            + Syncronization of bits using internal clock established between both sender and reciever.

    + **Which layers are the “hardware layers”? What does that mean?** 
        + Hardware Layers are Physical, Data link, and Network.
        + They are the only layers that deal with data transmission through physical devices. 

    + **Which layers are the “software layers”? What does that mean?**
        + Software Layers are: Session, Presentation, and Application
        + They are the only layers that deal with data transmission in a purely digital way.

[What Is Wireshark and How Is It Used?](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)

+  **Questions**
    
    + What is Wireshark?
        + Wireshark is a data analysis tool. It shows data through out the layers.
    + What is a packet?
        + A packet is data send through the network layer.
    + What 3 high-level things does Wireshark accomplish?
        + Packet Capture
        + Filtering
        + Visualization
            + Shows data and its information.
            
    
## **Things I want to know more about**
+ If TCP/IP is the in place model why do we still talk about OSI.