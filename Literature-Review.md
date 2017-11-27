## **A Review of the Computer Science Literature Design and Implementation of a Virtual Local Area Network with using Cisco Operating System**

Özde ÖZAŞ, Buğra YILMAZ, Esra Nur YÜCEL

{c1311043,c1311061,c1311063}@student.cankaya.edu.tr

Cankaya University, Turkey

November 26, 2017

**Abstract**

The purpose of this document is describing the and implementation of a Virtual Local Area Network with using Cisco Operating System. This design aims to design VLANs are commonly incorporated into network design making it easier for a network to support the goals of an organization. The project will cover how to code VLANs and VLAN trunks. It will also examine security considerations and strategies relating to VLANs and trunks, and best practices for VLAN implementation and design. This document includes detailed information about requirements of the project. It reflects the identified constraints and proposed software functionalities. 

**1. Introduction**

In recent years there has been rapid growth in cloud computing, social networking technologies and internetworking technologies. Therefore, the need is increasing with each passing day that the Network Engineers all over the world. Network performance is an important factor in the productivity of an organization. One of the technologies used to improve network performance is the separation of large broadcast domains into smaller ones. Network Engineers want to reduce the need for expensive routers. In addition to this,they want to  data transmission that is more secure,minimize traffic. The project has become necessary to develop due to lack of these cloud computing, social networking technologies and internetworking technologies. Because of the above reasons, A virtual local area network (VLAN) will be investigated and applied in this project.

**1. 1. Design and Implementation of a Virtual Local Area Network with using Cisco Operating System**

   Hubs, switches and routers. They are most important devices for network designing. Hubs
were using in early 10BASE-T networks in 90’s. In the following years switches are using in
networks instead of hubs even today. Switches are connect end devices in same network and
using for frame switching in networks. Routers have been using in networks from the
beginning. They are routing packets between different networks. Also that two device is the
name resource of Cisco’s number one topic, Routing and Switching.
    
   LAN technology was a main technology in networks; However, network engineers
realized, LAN technology with time. IEEE developed a new network technology can be used
together with LANs. That technologs' name is VLAN. Now we look at difference between
LANs and VLANs. Difference can be summarized as:
    
* VLANs have better performance than LANs.
* In VLANs, Network administration work is less when compared to LANs. LANs require
physical administration as the need for recabling, the location of the user changes,
reconfiguration of routers, addressing the new station and hubs arises.
* VLANs reduce the need for expensive routers. Thus, the vlan reduces the cost.
* Data transmission is more secure on VLANs.
* VLANs reduce latency, switches are used instead of routers unlike in traditional LANs,
VLAN creates broadcast domains and VLANs can help to minimize traffic. For example,
if the broadcast traffic is meant for ten users, they can be placed on ten different VLANs
which will in turn reduce the traffic.

   Association’s developed many standards, protocols and technologies used with routers
and switches during this time period. One of these technologies is Virtual LAN (VLAN) and
its protocols.

[1] By default, switches break up collision domains and routers break up broadcast domains.
Nowadays, modern network design is characterized by a flatter architecture when compared
to earlier designs. Switches are key devices for that modern flatter architecture. Well, how do
we break up broadcast domains in network which builded only switches? By creating VLANs
using switches. Using VLAN technology, logical networks are created on the devices that
support this technology.[2] These logical networks are actually split broadcast domains.

[How Virtual local area network Configuration, Works on Cisco Switches](http://www.ciscotr.com/vlan-konfigurasyonu-2.html)



![Figure 1: shows an example of VLAN as Logically Defined Networks. There are 3 separate departments: engineering, marketing and accounting departments. Each department is assigned to another VLAN.](https://www.cisco.com/c/dam/en/us/td/i/000001-100000/15001-20000/16501-17000/16751.ps/_jcr_content/renditions/16751.jpg)

[3] VLANs make easy to create and administration of logical groups which can
communicate among themselves. Of course they must be on the same LAN. VLANs also
simplify administration of moves, adds, removes and all other changes in hosts of these
logical groups. VLANs are often associated with IP subnetworks. [4] For example, all the
end stations in a particular IP the subnet belongs to the same VLAN.

[5] Use more VLANs which have a small number of devices improve campus LANs in
many ways.

* VLANs reduce CPU overhead on devices by reducing the number of devices.
* VLANs reduce security risks by reducing the copies of frames sent and receive
unnecessarily.
* Also another security advantage is VLANs keep important data inside VLAN, hosts
who in other VLANs can’t see any data from other VLANs even if in same campus
LAN.
* Network engineers are more flexible to design networks with VLANs. Engineers can
create VLANs by campus LAN requirements.
* Problems in one VLAN don’t effect all campus LAN and can solve quickly within
inoperative VLAN.

[6] Packets can’t pass directly to another VLAN in same switch or connected different
switches. If you want connect VLANs to another VLAN, you must add router to network
design or use Layer 3 switches (multilayer switch) instead of Layer 2 switches.

[7] Two types of ports are use in VLANs. Access ports and trunk ports. Administrators
can choose right type for configure VLAN. Switches’ access ports are used for connected to a
host and trunk ports are used for connected to other switches. An access port work in single
VLAN. Administrator can create an access port by statically configured or dynamically
assigned. Also a trunk ports works in multiple VLANs, and they can be created manually
configured or run with a protocol like VLAN Trunking Protocol (VTP).

[8] Number of links between switches increase quickly when adding new VLANs to
network. That situation forced associations and network engineers to find a new solution for
reduce cabling and efficient use of physical interfaces. End of that process, the solution was
VLAN Trunks. A trunk link can transport more than one VLAN through a single switch port.
Trunk links are most beneficial when switches are connected to other switches or routers. A
trunk link is available for all active VLANs. Active VLANs can transport frames between
switches using a single trunk link.

[9] To know to which VLAN a frame belongs, the sending switch, router, or PC adds a
header to the original frame, with that header having a field in which to place the VLAN ID of
the associated VLAN. In this way, one trunk link can be enough for all VLANs. Two main
trunking protocols available for adding VLAN ID to the header. Inter-Switch Link (ISL)
defined by Cisco and 802.1Q defined by IEEE. Nowadays, many network devices even
Cisco’s recent switches support only 802.1Q.

[10] Host mobility can be easier with VLANs. If administrators want to use wireless in
network, they allocate a single VLAN for wireless network. In this way, hosts can retain their
original IP addresses when they move from one access point to another. These hosts can be
use laptops, mobile phones, tablets etc. Hosts can stay connected to network uninterrupted
even if they move across the campus.

**2. VLAN and Cloud Technology**

   Cloud technology is the simplest online storage service that provides operational
convenience with web-based applications that do not require any installation. All the
applications, programs and data stored on the internet in the cloud, we can easily provide
access to programs and data. Cloud-based services that provide convenience for users and
their daily lives and save them from hardware hitches have been around 3 years for my life.

[11] Network virtualization is the key to the current and future success of cloud
computing. The most important supporter for all virtualisations is the Internet and various
computer network technologies. It turns out that the computer network itself needs to be
virtualized. Several new standards and technologies have been developed for network
virtualization.

[Subharthi Paul and Raj Jain. (2013, 11 November). IEEE Communications Magazine.](http://ieeexplore.ieee.org/abstract/document/6658648/)

[12] VLAN is important technology of all network branches. Cloud computing is one of
them. Data centers are most important places for the cloud computing. In addition to virtual
machine is one of the most important atomic units of a modern data center.

   Server virtualization is a key component in cloud computing, offering native agility,
standardization, mobility, and resilience to applications deployed in such environments. At
the same time server virtualization create simple but challenging problem: How to control
Virtual Machine traffic inside of a hypervisor.

   VLAN is the best traffic isolation way for virtual networking solutions. Imagine two VM
connect same VLAN, they can exchange frames. If they connect from different VLANs, VMs
isolated to each other. If necessary, router as a layer 3 device is solution for connects them.

   VMware created the concept of the virtual switch in the early 2000’s. Briefly, simplified
Layer 2 Ethernet switch software working on hypervisor for control VM traffic.


   vSwitch is used the physical NICs as uplinks, conducting VM traffic beyond the
access switch. vSwitch can forward frames between VM and physical switch. All VMs
emulates at least one NIC. Real ethernet frames sending and receiving by that virtual
technology. vSwitch decides the road of frames, after analyzing the destination MAC address.
vSwitch route the frame to physical NIC or to VM which connected to the same VLAN.

   vSwitch support more than one VLAN in these interfaces. Using VLAN tagging in its
physical NICs. Based on the 12-bit VLAN ID field defined in the IEEE 802.1Q standard.

**3. Buffer overflow: is one of the Main problems on switches**

[13] Cisco IOS can not handle a specially crafted Virtual Trunking Protocol(VTP)  summary advertisement  with an overly long VLAN name. Buffer overflow vulnerability can allow a remote or unauthenticated attacker to execute arbitrary code. Also this vulnerability can cause a denial-of-service condition. Cisco's VLAN Trunking Protocol adds, deletes, and renames the Virtual Local Area Network throughout the entire network. The Virtual Trunking Protocol is supported by IOS and CentOS operating systems. There are a buffer overflow vulnerability in some versions of IOS and CatOS when their handling of certain VTP summary advertisements.Depending on local network configuration, reaching the target system on a trunk enabled port may limit the systems from which the attacker can stage an attack. Following the workarounds can lead to a security vulnerability. VTP domain password can applied. VTP domain password is standard suggested practice.

Workarounds:
	
* Administrators are advised to apply the appropriate update.
* Administrators are advised to set passwords on VTP domains.
* Administrators are advised to restrict access to affected devices.
* Administrators are advised to monitor affected systems for signs of suspicious activities

[Cisco IOS VTP VLAN Buffer Overflow Vulnerability](https://tools.cisco.com/security/center/content/CiscoSecurityAdvisory/Cisco-SA-20060913-CVE-2006-4776)

**4.Conclusion**

The purpose of this project is to design VLAN that make easy to create and administration of logical groups which can communicate among themselves. VLAN as Logically Defined Networks. Using VLAN technology, logical networks are created on the devices that support this technology. This technology(VLAN) allows the reduce CPU overhead on devices by reducing the number of devices reduce security risks by reducing the copies of frames sent and receive unnecessarily.Also another security advantage is VLANs keep important data inside VLAN, hosts who in other VLANs can’t see any data from other VLANs even if in same campus LAN.It is more flexible to design networks with VLANs.

**References**
1. Lammle, T. (2013). _CCNA Routing and Switching Complete Study Guide._
_Indianapolis_, IN, USA: John Wiley & Sons, pp. 460
2. How Virtual local area network Configuration, Works on Cisco Switches
http://www.ciscotr.com/vlan-konfigurasyonu-2.html
3. IEEE Computer Society, “IEEE Standard for Local and metropolitan area networks,”
_Virtual Bridged Local Area Networks_. 2006, pp. 2.
4. “VLANs are often associated with IP subnetworks”, _Cisco Connected Grid Ethernet_
_Switch Module Software Interface Card Configuration Guide_, pp.11-1
5. Odom, W. (2016). _CCENT/CCNA ICND1 100-105 Official Cert Guide_. Indianapolis,
IN, USA: Cisco Press, pp. 245.
6. Cisco, “Catalyst 4500 Series Switch Software Configuration Guide, IOS XE 3.10.0E,”
_Understanding and Configuring VLANs_. pp.1.
7. M. Yu, J. Rexford, X. Sun, S.Rao and N.Feamster, “A Survey of Virtual LAN Usage
in Campus Networks,” _IEEE Communications Magazine_, pp. 99, 2011.
8. Hucaby, D. (2015). _CCNP Routing and Switching SWITCH 300-115 Official Cert_
_Guide_. Indianapolis, IN, USA: Cisco Press, pp. 101-102.
9. Kocharians, N. and Palúch, P. (2015). _CCIE Routing and Switching v5.0 Official Cert_
_Guide_, Volume 1, Fifth Edition. Indianapolis, IN, USA: Cisco Press, pp. 69.
10. M. Yu, J. Rexford, X. Sun, S.Rao and N.Feamster, “A Survey of Virtual LAN Usage
in Campus Networks,” _IEEE Communications Magazine_, pp. 101, 2011.
11. Subharthi Paul and Raj Jain. (2013, 11 November). _IEEE Communications Magazine_.
http://ieeexplore.ieee.org/abstract/document/6658648/
12. Santana, G, A, A. (2016). _CCNA Cloud CLDFND 210-451 Official Cert Guide_.
Indianapolis, IN, USA: Cisco Press, pp. 152-154.
13. Cisco, (2006, 13 September). _Security Advisories and Alerts_
https://tools.cisco.com/security/center/content/CiscoSecurityAdvisory/Cisco-SA-20060913-CVE-2006-4776

