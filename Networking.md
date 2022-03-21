# **Chapter 14: Networking**

### **Network Topologies**

A physical network topology is how a network is wired. There are several types of topologies and large networks can use multiple combinations of them within the network.
Different Types of Topologies:
* Star
* Extended Star
* Hierarchical
* Ring
* Bus 
* Mesh

![typesoftops](https://user-images.githubusercontent.com/78172218/159331145-3a7fff74-0081-4933-bcfe-7ccb9e59a08a.JPG)

The star topology is the most commonly used topology in today’s networks. Within a star topology each network device connects to a hub or switch. A switch is the preferred central device as it is smarter than a hub. A hub broadcasts data to all ports while a switch stores MAC addresses in a table and sends data to only the device it’s intended for. The star topology allows for device failure without the network failing as a result, as the switch/hub is what is connecting the devices and not the devices themselves.

### **The OSI Model**

The Open Systems Interconnect (OSI) model is a standard for information transfer across networks. It provides structure and rules for how the information is transferred. The model is broken down into 7 layers. The division of networking makes it easier for manufacturers to develop new technologies at a faster rate as well as allows for networking concepts to be taught more easily. 

**The 7 Layers of the OSI Model**

![OSI Model](https://user-images.githubusercontent.com/78172218/159331156-588952ee-b6b2-4fd8-b2b8-624ccd7d3fc5.JPG)

Each layer of the model, with the help of the layer before it, adds information to the data traversing the network. Each layer performs a unique function and interacts with the surrounding layers. The bottom three layers are responsible for the physical delivery of data across a network, while the top four layers make sure that the data is delivered properly between computers and their individual processes.

![moreOSI](https://user-images.githubusercontent.com/78172218/159331159-26ce265b-cba0-40a9-80c9-911c6fda9acc.JPG)

The data being sent through the network is referred to by different names depending on which layer the data is located.
* Physical Layer = Bits
* Data Link Layer = Frame
* Network Layer = Packet

### **The TCP/IP Model**
 
Transmission Control Protocol (TCP) and the Internet Protocol (IP) are the protocol suite used in networking today. A protocol suite is a group of protocols that work together, TCP/IP are both network protocols and are required for accessing the internet. TCP/IP aren’t the only protocols in the suite, there are many others. DHCP, FTP, HTTP are a few of the others that are also a part of the suite. The TCP/IP model has 4 layers which makes it easier to study and understand compared to the 7 layer OSI model.

**Four Layer of TCP/IP Model**

![TCPIPLAYER](https://user-images.githubusercontent.com/78172218/159337223-46544b2a-838e-4343-8434-a97f4ca8df2c.JPG)

### **Network Addressing**

There are different types of addressing, MAC and IP. A MAC address is associated with a physical device’s NIC and is a layer 2 physical address. It is a 48 bit number and it is unique for every device on a network. The first 24 bits of the MAC address represent the manufacturer of the device.
 An IP address is a layer 3 address and is addressed in a much more organized way (dotted decimal notation). There are two types of IP addresses, IPv4 and IPv6. Within LANs IPv4 is the most common IP addressing, it is a 32 bit number that is used when multiple networks are connected or when accessing the internet. IPv4 addresses are separated into four sections known as octets, each section separated by a period and representing 8 bits. The numbers represented by the bits can be between 0-255.
IPv6 addresses are 128 bits and in hexadecimal format. They are mainly used by corporate devices and by some ISPs. With limited IPv4 addresses, IPv6 will become more common as time goes on. Many network cards are assigned IPv6 addresses even if they aren’t used.
There are different classes of IP addresses, A-E. Class A-C addresses are used by network devices. Class D addresses are used for multicasting, and Class E addresses are used for experimentation. To determine an IP addresses class all you have to do is look at the first octet of the address. 

![ipclass](https://user-images.githubusercontent.com/78172218/159340897-94529b41-1d66-4804-9fb9-c7ac251b0582.JPG)

IP addresses can also be classified as either public or private. Private IPs are not allowed to be transmitted across the internet, the ISP translates them to a public IP that is seen on the internet.

![privateIP](https://user-images.githubusercontent.com/78172218/159340905-d2fdfd9c-e895-40ec-9998-3c88c65843a2.JPG)

IP addresses have two major parts, the **network number** and the **host number**. The network number represents the network that the computer is on, all computers within the same network have the same network number. The host address represents the specific computer on the network. All computers on the same network have unique host numbers. The number of bits that represent these parts of the address depends on the class of IP address that is used.

![networkhostnum](https://user-images.githubusercontent.com/78172218/159344032-87fbd2d4-14e2-49a3-b711-6f302ca0388c.JPG)


Subnet Masks are used to determine what part of the IP address represents the network and which represent the host. They dictate where the network portion of the network ends and where the host portion begins. There are default subnet masks for the different IP classes, but they do not always follow the class boundaries. CIDR or classless inter-domain routing is used to allocate IP addresses based on the number of hosts that are needed for the network.

![netmasks](https://user-images.githubusercontent.com/78172218/159344001-a16128bc-469d-4358-b690-8ca3fec00910.JPG)

### **Network Troubleshooting**
 
There are a lot of different tools at your disposal when it comes to troubleshooting network problems. Commands like ```ping``` can help identify connectivity issues, ```ipconfig``` or ```ifconfig``` (depending on the operating system) shows configuration and network details, ```tracert``` displays packet paths and latency on a network, ```nslookup``` allows you to see domain names and their associated IP addresses, and the ```net``` and ```netdom``` commands allow you to manage many aspects of your network or workstations. Knowing what tools you have to help diagnose problems is important for quickly resolving issues and maintaining network efficiency.


### **Guiding Questions**

**How would you classify Champlain's network (for example, is it a PAN, LAN, or WAN)? Justify your answer.**

I would say that Champlain’s network is a large LAN. The network spans the entire campus, which is several buildings and in some cases a large distance, but I think the scale is too small to be considered a WAN.


**Between the OSI and TCP/IP Model, which one seems more useful for describing networks? Justify your answer.**

I think that the TCP/IP model is probably better than the OSI model when it comes to describing networks, as that is what its focus is. There are less layers to learn about (only 4) compared to the 7 in the OSI model. This makes it a bit easier to understand because there's less information to have to worry about.

**Suppose a colleague came to you and said that they could not connect to a website. How might you use some or all of the network tools from this chapter to diagnose the problem?**

If they didn’t have access to the internet we could maybe try using ipconfig /all and finding the default gateway and pinging it to see if it’s connected and responding. You could also ping the site and see if it responds, if it responds by pinging the IP and not the name then it is probably a DNS issue.  I guess you could also use tracert to follow the packet and see if and when it gets caught up in the process of traveling to its destination.






