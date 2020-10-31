## pods:
     A pod consists of one or more containers that are collocated on the same host, and are configured to share a network stack and other 
     resources such as volumes.
## kubernetes node:
     A node is a host system, whether physical or virtual, with a container runtime and its dependencies (i.e. docker mostly) and several 
     kubernetes system components, that is connected to a network that allows it to reach other nodes in the cluster
## Underlay network：
     Underlay network is closer to the physical layer. It includes switches, routers, VLANs and so on. It is the basis on which overlay 
     networks are built. It tends to be less scalable due to technical limitations. However, since it’s closer to the actual hardware, it is 
     slightly faster than an overlay.
## Overlay network：
    Overlay network refers to the virtual network layer. In this type, you’ll hear terms like veth (virtual eth or virtual network interface), 
    and VxLAN. It is designed to be highly scalable than the underlying network. For example, while VLANs in the underlying network support 
    only 4096 identifiers, VxLAN can reach up to 16 million ones.
## Container Network Interface：
    A CNI is simply a link between the container runtime (like Docker or rkt) and the network plugin. The network plugin is nothing but the 
    executable that handles the actual connection of the container to or from the network, according to a set of rules defined by the CNI. So, 
    to put it simply, a CNI is a set of rules and Go libraries that aid in container/network-plugin integration.
## network plugin
   Every network plugin has a different approach for how a Pod IP address is assigned (IPAM), how iptables rules and cross-node networking are 
   configured, and how routing information is exchanged between the nodes.
   and A CNI plug-in is responsible for allocating network interfaces to the newly created containers. Kubernetes first creates a container 
   without a network interface and then calls a CNI plug-in. The plug-in configures container networking and returns information about 
   allocated network interfaces, IP addresses, etc. The parameters that Kubernetes sends to a CNI plugin, as well as the structure of the 
   response must satisfy the CNI specification, but the plug-in itself may do whatever it needs to do its job.
## IP forwarding
 the ability for an operating system to accept incoming network packets on one interface, recognize that it is not meant for the system itself, but that it should be passed on to another network, and then forwards it accordingly. This is what you need when you have for example a system setup that is sitting between two different networks and needs to pass traffic between them. On pretty much any Linux system, barring a few exceptions, this can be accomplished by editing the /etc/sysctl.conf file and adding or uncommenting a specific line.
## network bridge
   A network bridge is a device that divides a network into segments. Each segment represent a separate collision domain, so the number of collisions on the network is reduced. Each collision domain has its own separate bandwidth, so a bridge also improves the network performance.
A bridge works at the Data link layer (Layer 2) of the OSI model. It inspects incoming traffic and decide whether to forward it or filter it. Each incoming Ethernet frame is inspected for destination MAC address. If the bridge determines that the destination host is on another segment of the network, it forwards the frame to that segment.
![](https://geek-university.com/wp-content/images/ccna/network_bridge_explained.jpg)
In the picture above we have a network of four computers. The network is divided into segments by a bridge. Each segment is a separate collision domain with its own bandwidth. Let’s say that Host A wants to communicate with Host C. Host A will send the frame with the Host C’s destination MAC address to the bridge. The bridge will inspect the frame and forward it to the segment of the network Host C is on.

Network bridges offer substantial improvements over network hubs, but they are not widely used anymore in modern LANs. Switches are commonly used instead.

## Switches
Switches are basically multiport bridges. Although both types of devices perform a similar function, segmenting a LAN into separate collision domains, there are some differences between them:

* most bridges have only 2 or 4 ports. A switch can have hundreds of ports.
* bridges are software based. Switches are hardware-based and use chips (ASICs) when making forwarding decisions, which makes them much faster than bridges.
* switches can have multiple spanning-tree instances. Bridges can have only one.
* switches can have multiple broadcast domains (one per VLAN).
To better understand the difference between a bridge and a switch, consider the following example. Let’s say that we have a network of four computers. First, we will connect them together using a two-port bridge:
![](https://geek-university.com/wp-content/images/ccna/network_with_hubs_bridge.jpg)
Because the bridge has only two ports, we need to use hubs in order to connect all computers together. Only two collision domains are created. If Host A wants to send a frame to Host C, all computers on the network will receive the frame, since hubs forward the frames out all ports.

Now consider what happens if we replace the bridge with a switch. Since the switch has plenty of ports, no hubs are necessary. Each port is a separate collision domain and four collision domains are created. If Host A wants to send a frame to Host C, the switch will forward the frame only to Host C. Other hosts on the network will not receive the frame:
![](https://geek-university.com/wp-content/images/ccna/network_switch.jpg)
