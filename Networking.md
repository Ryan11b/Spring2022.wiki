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



