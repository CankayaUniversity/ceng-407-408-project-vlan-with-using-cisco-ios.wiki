
<h2> Design and Implementation of a Virtual Local Area Network with using Cisco Operating System </h2>

Özde ÖZAŞ-201311043, Buğra YILMAZ-201311061, Esra Nur YÜCEL-201311063

30/12/2017

#### Table of Contents
- [Introduction](#-1-introduction-)
    - [Purpose](#-purpose-)
    - [Heading 1.1.1](#-purpose-)
    - [Heading 1.1.2  **_some bold italic_**](#heading-112--some-bold-italic)
    - [Heading 1.1.1](#heading-111)
    - [Heading 1.1.2  **_some bold italic_**](#heading-112--some-bold-italic)
- [Heading 2](#heading-2)
    - [Heading 2.0.1](#heading-201)
        - [Heading 2.0.1](#heading-201)
    - [Heading 1.1.2  **_some bold italic_**](#heading-112--some-bold-italic)
        - [Heading 1.1.1](#heading-111)
        - [Heading 1.1.2  **_some bold italic_**](#heading-112--some-bold-italic)
        - [Heading 1.1.2  **_some bold italic_**](#heading-112--some-bold-italic)
- [Heading 2](#heading-2)
    - [Heading 2.0.1](#heading-201)
        - [Heading 2.0.1](#heading-201)
        - [Heading 2.0.1](#heading-201)
    - [Heading 1.1.2  **_some bold italic_**](#heading-112--some-bold-italic)
        - [Heading 1.1.1](#heading-111)
        - [Heading 1.1.2  **_some bold italic_**](#heading-112--some-bold-italic)
        - [Heading 1.1.2  **_some bold italic_**](#heading-112--some-bold-italic)
- [Heading 2](#heading-2)

<h4> List of Figures </h4>

Figure 1: An example of VLAN
 
Figure 2: All Sprints of the Project on the Table

Figure 3: The Gantt Chart of Work Plan

Figure 4: Class Diagram of Simulacrum project

Figure 5: Architecture Design of Simulation

Figure 6: Prototype of VLAN Project with using Cisco Operating System

Figure 7: Trunk link between two VLAN aware bridges

Figure 8: Access link between a VLAN-aware bridge and a VLAN-unaware device

<h2> 1. INTRODUCTION </h2>
<h3> 1.1 Purpose </h3>

The purpose of this Software Design Document is providing the details of project titled as “Design and Implementation of a Virtual Local Area Network with using Cisco Operating System”.

The organizations of the designs can change frequently and in this case we have to adapt the changing organizations of these designs. Redesigning or reconfiguring is vulnerable. Errors can lead to network interruptions. [1] Enterprise network operators must frequently change the design of their networks to reﬂect new organizational needs, that may arise due to the addition of new hosts, movement and reorganization of departments and personnel, revision of security policies, and upgrading of router hardware. Networks have high-level goals. These could be security and performance. These top-level targets are embedded in low-level configurations. Restructuring corporate networks is challenging in this sense. Regular changes are often necessary. It is necessary to make changes to more than one device while changing a specific design. There are dependencies between configurations in managing networks. This can cause complexity. Thus, in reconfiguration and redesign, errors may occur. Errors in changing conﬁgurations have been known to result in outages, business service disruptions, violations of Service Level Agreements (SLA) and cyber-attacks [2], [3], [4]. When a company is developing, it needs new departments and host categories. Similarly, it can be in situations such as merging or closing departments. That's why we need VLANs. In a network without VLANs, network management is a challenge. In VLANs, Network administration work is less. [5] VLANs make easy to create and administration of logical groups which can communicate among themselves. Network engineers are more flexible to design networks with VLANs. VLANs can help to minimize traffic. [6] Our results show that our VLANs and algorithms can produce significantly better designs than current practice, while avoiding errors and minimizing human work.


The purpose of this project is describing the implementation of a Virtual Local Area Network with using Cisco Operating System. This design aims to design VLANs are commonly incorporated into network design making it easier for a network to support the goals of an organization. The project will cover how to code VLANs and VLAN trunks. It will also examine security considerations and strategies relating to VLANs and trunks, and best practices for VLAN implementation and design. This document includes detailed information about requirements of the project. It reflects the identified constraints and proposed software functionalities. Moreover, In order to provide a better comprehension, this SDD includes various diagrams such as UML diagram of the project, activity diagram and block diagram.

<h3> 1.2 Scope </h3>

This document contains a complete description of the design of VLAN:  is the logical grouping of network users and resources on a local area network (LAN) and is assigned to ports on the switch.

The need is increasing with each passing day that the Network Engineers all over the world. Network performance is an important factor in the productivity of an organization. One of the technologies used to improve network performance is the separation of large broadcast domains into smaller ones. Network Engineers want to reduce the need for expensive routers. In addition to this,they want to  data transmission that is more secure,minimize traffic. The project has become necessary to develop due to lack of these cloud computing, social networking technologies and internetworking technologies. Because of the above reasons, A virtual local area network (VLAN) will be investigated and applied in this project.
	
The purpose of this project is to design VLAN that make easy to create and administration of logical groups which can communicate among themselves. VLAN as Logically Defined Networks. Using VLAN technology, logical networks are created on the devices that support this technology. [	7] A VLAN is a switched network that is logically segmented, by functions, project teams, or applications rather than on a physical or geographical basis. Cisco IOS (Internetworking Operating Systems) and Packet Tracer Simulation program will be used to coding the switches and network design in this project. If you want to reconfigure the devices, you do not need to unplug the devices and carry them. Instead of all this, we can use VLANs to reconfigure. This technology(VLAN) allows the reduce CPU overhead on devices by reducing the number of devices reduce security risks by reducing the copies of frames sent and receive unnecessarily.Also another security advantage is VLANs keep important data inside VLAN, hosts who in other VLANs can’t see any data from other VLANs even if in same campus LAN.Network engineers are more flexible to design networks with VLANs. Engineers can create VLANs by campus LAN requirements.Problems in one VLAN don’t effect all campus LAN and can solve quickly within inoperative VLAN.This project creates opportunities such as flexible, efficient cost, more secure,minimize traffic etc. 

![An example of VLAN design](https://i.hizliresim.com/JO0PYE.png)

_Figure 1:_ An example of VLAN design

When a company is developing, it needs new departments and host categories. Similarly, it can be in situations such as merging or closing departments. Making changes to VLANs can cause complexity. The process of redesigning and reconfiguring VLANs can be complex and error-prone as we discuss above. Sometimes this may be possible by well-chosen design strategies. VLAN's offer a number of advantages over traditional LAN's. These are:

* Performance

* Formation of Virtual Workgroups

* Simplified Administration

* Reduced Cost

* Security


A VLAN consists of a number of end systems, either hosts or network equipment (such as bridges and routers), connected by a single bridging domain. The bridging domain is supported on various pieces of network equipment such as LAN switches that operate bridging protocols between them with a separate group for each VLAN.[8]. Routers must be only used to communicate between  two VLANs.
There are a few things to consider when designing VLANs.

* Correctness criterion: If a different machine belongs to a different category, it should be placed in a different VLAN.
* Feasibility criterion: [9] The maximum number of hosts a VLAN can have is determined by the size of the IP block it is assigned. For example, a VLAN with a /24 IP block can have no more than 256 hosts.
* Performance and cost criteria: [10] Hosts in the same VLAN belong to the same broadcast domain, and it is important to keep the cost of broadcast trafﬁc small.

<h3> 1.3 Glossary </h3>

| Term | Definition |
| --- | --- |
| Cisco IOS | Cisco network devices need an operating system like PC. Cisco calls this OS the Internetworking Operating Systems (IOS). |
| Router | Network layer device that determine the best path in forwarded network traffic. Routers forward packets between networks. Routers known as gateway in network topologies. Cisco 2911 that we used in our network is a new and trend router of Cisco. |
| Switch | Data link layer device that forward frames according to destination address of frames. Cisco 2960 that we used in our network is a common switch of Cisco. |
| Interface | Connection between two devices. Also configure ports with `interface` command in Cisco IOS. |
| Cisco Packet Tracer | Cisco network simulation software. |
| Network Topology | Arrangement of network devices and connections in a networking structure. |
| VLAN Trunk | Trunk is a link (connection) type between devices. Trunking add VLAN identification informations in frame headers. In this way, many VLANs connected together with one trunk link. |
| Broadcast Domain | Device group that will receive broadcast frame creating from any device in the same group. |
| Campus LAN | Campus LAN build by interconnected LANs. All network equipments of Campus LAN owned by campus user. (University, company etc.) |
| Access Point | Network device that create wireless connection for Wi-Fi devices to connect wired networks. |
| DHCP | Dynamic Host Configuration Protocol. DHCP configure host parameters for connect hosts to network, such as IP address, Subnet Mask, Default Gateway etc. |
| Media | Physical environments which transmitted data signals between network devices. |
| Copper Straight-Through | Network media that use for connect to different type of devices. Such as, PC – Switch connection. |
| Copper Cross-Over | Network media that use for connect to same type of devices. Such as, Router - Router connection. |
| Subnet Mask | 32 bit IP address mask. Subnet Masks divides the IP addresses for networks and hosts. |
| Default Gateway | Router that start forwarding packets to other networks. |
| VoIP | Voice over Internet Protocol. VoIP deliver voice communications over IP with VoIP Phones. |
| Participant | The user who interacts with the Virtual Local Area Network environment. |
| Scrum | Scrum is a methodology which is an agile software development process. |
| UML Diagram | It is a modelling language which is used in Software Engineering. |
| Block Diagram | The type of schema which the components in the system are displayed in blocks. |
| SDD | Software Design Document. |

<h3> 1.4 Overview of Document </h3>
	
The remaining chapters and their contents are listed below.

Section 2 is the Architectural Design which describes the project development phase.
Also it contains class diagram of the system and architecture design of the project which describes actors, exceptions, basic sequences, priorities, pre-conditions and post conditions.
	
Section 3 is related to prototype. In this section, we have shown the sample of VLANs in the prototype and have described simulation.
 
<h3> 1.5 Motivation </h3>

We are a group of students in computer engineering department who are interested in social networking technologies and internetworking technologies. As a group, we have taken the course of internetworking, computer network and data communications for a better understanding in Network management. We aimed to design VLAN that make easy to create and administration of logical groups which can communicate among themselves in this project. We have used the Cisco IOS (Internetworking Operating Systems) and Packet Tracer Simulation program were used to coding the switches and network design in this project. So in order to increase our knowledge in this field, we have researched cloud technologies and buffer overflow algorithms. For virtual local area network technologies, firstly we have install Packet Tracer Simulation which we can design vlan. We have read documents for how to design VLAN in Cisco Certified Network Associate Study Guide. 

<h2> 2. ARCHITECTURE DESIGN </h2>

<h3> 2.1 VLAN Design Approach </h3>

For developing the project, we are using Scrum which is an agile software development process. There are some advantages of Scrum. The essence of each Sprint is the same, but it is divided into various sub-branches that differ in their process. It is aimed primarily at developing important requirements for the project. Scrum provides an environment that allows to build up a strong team. We define a 'goal' each time and every time, we do try to reach it together. Scrum shows the overall scenery of our on-going project. After every sprint, we have a new release which provides  the chance to try newly implemented components of the product (continuous integration). Figure 3 represents four sprints of the project on the table. We schedule meetings every week and we discuss about both the implemented components and the future ones. Development team should have a daily meeting every morning which should be maximum 15 minutes. With this daily meeting, everybody know each other’s tasks. This meeting is an opportunity for the Scrum Team to develop itself. We can reduce the risk of conflicts and this makes development faster.It is better to show everything you’ve got and make the best of the feedback you get. Sometimes we change our components because there can be misunderstandings, but if youare working with Scrum, change is the norm and you have to tolerate changes which prevents future too large changes. 
Scrum is the most suitable methodology for the project.

![All Sprints of the Project on the Table](https://i.hizliresim.com/yzO4ML.jpg)

_Figure 2:_ All Sprints of the Project on the Table

Gantt Chart in Figure 4 includes three parts which are research & documentation and sprints part. A Gantt Chart in which a series of horizontal lines shows the amount of work done or production completed in certain periods of time in relation to the amount planned for those periods. This Gantt Chart explains tasks and subtasks in a chart with status and chronological relationships. This gives a full picture of the progression of the project at a single glance, and helps identify potential or existing delays. Once a task is created, it can still be modified directly from the table or Gantt chart. Each activity is represented by a bar; the position and length of the bar reflects the starts date, duration and end date of the activity. First approximately 2 months are spent using waterfall for research and documentation which include information regarding project. After documentation, there are 4 sprints. After completing testing and release at the end of each sprints, if there are any tasks which are not completed, extra working days have been reserved for the purpose of completing these tasks.

* What the various activities are
* When each activity begins and ends
* How long each activity is scheduled to last
* Where activities overlap with other activities, and by how much
* The starts and end date of the whole project

![Gantt Chart of Work Plan](https://i.hizliresim.com/o6bBnQ.jpg )

_Figure 3:_ Gantt Chart of Work Plan

<h4> 2.1.1 Class Diagram </h4>

![Class Diagram of Simulacrum Project](https://i.hizliresim.com/ZO8G2g.jpg)

_Figure 4:_ Class Diagram of Simulacrum Project

_Figure 4_ displays information about connections between the systems. HostDevice Class is the starting system. It is responsible for connections between actors and other two main systems. Actor class represents all the users who use the system. Participant class is for users who will use the host device for connection network by attending any VLAN. Admin class is for actor which manages the system. Switch class is the switch device in network design. Interface class represent physical ethernet ports on switch device. Vlan class is show vlan information in upper interface class. Router class is router device in network design. TelephonyService class represent VoIP informations in router. DHCP IP Pool class manage IP address pool in router’s telephony service. 

<h3> 2.2 Architecture Design of Simulation </h3>

![Architecture Design of VLANs](https://i.hizliresim.com/LOq16V.jpg)

_Figure 5:_ Architecture Design of VLANs

<h4> 2.2.1 Internet Management </h4>

**Summary:** This system is used by participant and admin. Participant can connect and exit from the system. In addition to this, admin can configure network devicesand exit from the system.

**Actor:** Participant, Admin

**Precondition:** Participant must starts the device which have internet connection. Admin must connectnetwork device configuration interface.

**Basic Sequence:**

1. Participant must have device which have internet connection.
2. Participant can starts software which need internet connection.
3. Admin can connect the network device and configuredevice by Command Line Interface.
4. Admin must enter passwords of device if passwords set before.
5. Participant and admin can exit from the system by shutdown software or device.

**Exception:** Password input can be failed.

**Post Conditions:** None

**Priority:** Medium

<h4> 2.2.2 Configure Management </h4>

**Summary:** This system is used by participant and admin. Participant can attend to VLANand exit from the system. Admin can attend to VLAN, create VLAN, change VLAN name, delete VLAN, add interface to VLAN, delete interface to VLAN, create bridges between VLANs, shutdown all connectionsand exit from the system.

**Actor:** Participant, Admin

**Precondition:** Participant must starts the device which have internet connection. Admin must connect network device configuration interface.

**Basic Sequence:**

1. Participant must have device which have internet connection.
2. Participant can starts software which need internet connection.
3. Admin can connect the network device and configure device by Command Line Interface.
4. Admin must enter passwords of device if passwords set before.
5. Admin must control all hosts and other devices in network before change VLAN structures.
6. Admin can create VLAN in Command Line Interface of switch.
7. Admin can change VLAN name in Command Line Interface of switch.
8. Admin can add and delete interface to VLAN in Command Line Interface of switch.
9. Admin can create bridges between VLANs in Command Line Interface of router.
10. Admin can shutdown all connections in Command Line Interface of network devices.
11. Participant and admin can exit from the system by shutdown software or device.

**Exception:** Password input can be failed.

**Post Conditions:** None

**Priority:** Medium

<h4> 2.2.3 VOIP Management </h4>

**Summary:** This system is used by participant and admin. Participant can IP phone call, regular phone call, end call, change user settings, change device settings andshutdown phone connection in the system. Admin can change user settings, change device settings, assign IP address to IP phones, assign phone number to IP phones, shutdown connections and exit from the system.

**Actor:** Participant, Admin

**Precondition:** Participant must have and start the IP Phone. Admin must connect network device configuration interface.

**Basic Sequence:**

1. Participant must IP Phone which have internet connection.
2. Participant must starts IP Phone.
3. Participant can IP phone call by hold handset and enter contact person IP phone number.
4. Participantcan regular phone call by hold handset and enter contact person regular phone number.
5. Participant can end call by put handset in its place.
6. Participant can change user settings and device settings from IP Phone options menu by using IP Phone screen.
7. Participant can shutdown phone connection by disconnect power or ethernet cable of IP Phone.
8. Admin can connect the router and configure IP Phones by Command Line Interface of Router’s Telephony Service configuration.
9. Admin must enters passwords of router if passwords set before.
10. Admin must controls all IP Phones in network before change VoIP structure.
11. Admin can change user settings and device settings in Command Line Interface of Router’s Telephony Service configuration.
12. Admin can assign IP address and phone IP numbers to IP Phones in Command Line Interface of Router’s Telephony Service configuration.
13. Admin can shutdown IP Phone connections in Command Line Interface of Router’s Telephony Service configuration.
14. Admin can exit from the system by shutdown software or router.

**Exception:** Password input can be failed.

**Post Conditions:** None

**Priority:** Medium

<h2> 3. PROTOTYPE OF VLAN PROJECT </h2>

<h3> 3.1 Modelling of VLANs </h3>

![Prototype of VLAN Project with using Cisco Operating System](https://i.hizliresim.com/4GE6gY.jpg)

_Figure 6:_ Prototype of VLAN Project with using Cisco Operating System

<h4> 3.1.1 VLAN names and Functions </h4>

In our project, we designed a total of 8 virtual local area networks. VLANs are named:

* Vlan1 is default Vlan.
* Vlan2 & Vlan3 are basic Vlan.
* Vlan4 is a wireless Vlan.
* Vlan5 is a VOIP Vlan.
* Vlan6 is a VOIP data Vlan.
* Vlan90 is a native Vlan.
* Vlan99 is a management Vlan.

**VLAN-1 (Default Vlan)**

The virtual switch supports the each it of these VLAN types. The purpose of each is to assist in the management of VLAN assignments and traffic flow through the virtual switch.

Cisco switches always have Vlan1 that the default Vlan. We can't change or delete the default VLAN, it is mandatory.

**VLAN-90 ( Native Vlan)**

The native VLAN is the only VLAN which is not tagged in a trunk. In other words, native VLAN frames are transmitted unchanged. Native Vlan traffic traverse untagged. There is no tagging.

**VLAN-99 ( Management Vlan)**

Management VLAN is used for managing the switch from a remote location by using protocols such as telnet, SSH, SNMP, syslog etc. It is used to support remote connections from network administrators. Normally the Management VLAN is VLAN 1. But you can use any VLAN as a management VLAN. 
	
**VLAN-2 & VLAN-3 (Basic Vlan)**

Basic VLANs is defined Networks for making easy to create and administration of logical groups which can communicate among themselves.

**VLAN-4 Wireless VLAN**

The basic wireless components of a VLAN consist of an access point and a client associated to it through wireless technology. The access point is physically connected through a trunk port to the network VLAN switch on which the VLAN is configured. The physical connection to the VLAN switch is through the access point Ethernet port. [11]

**VLAN-5 VOIP VLAN**

The voice VLAN feature enables access ports to carry IP voice traffic from an IP phone.

**VLAN-6 VOIP DATA VLAN**

The VOIP Data VLANs use hubs between phones to connect cables. In other words, it behaves like any other VLAN but can be connected to the phone.

<h4> 3.1.2 Types of Connections for Project </h4>

* Trunk Link
* Access Link

![Trunk link between two VLAN-aware bridges.](https://i.hizliresim.com/OyGQq3.png)

_Figure 7:_ Trunk link between two VLAN-aware bridges.

![Access link between a VLAN-aware bridge and a VLAN-unaware device.](https://i.hizliresim.com/0GYOqV.png)

_Figure 8:_ Access link between a VLAN-aware bridge and a VLAN-unaware device.

<h2> 4. REFERENCES </h2>

1. Reference: Xin Sun, Yu-Wei E. Sung, Sunil D. Krothapalli, and Sanjay G. Rao , “A Systematic Approach for Evolving VLAN Designs”, IEEE INFOCOM, 2010.
2. R. Mahajan, D. Wetherall, and T. Anderson, “Understanding BGP misconﬁguration,” in Proc. ACM SIGCOMM, Aug. 2002.
3. Z. Kerravala, “Conﬁguration management delivers business resiliency,” The Yankee Group, Nov. 2002. 
4. S. Narain, “Network conﬁguration management via model ﬁnding,” in Proc. Large Installations Systems Administration (LISA) Conference, 2005.
5. IEEE Computer Society, “IEEE Standard for Local and metropolitan area networks,” Virtual Bridged Local Area Networks. 2006, pp. 2.
6. Reference: Xin Sun, Yu-Wei E. Sung, Sunil D. Krothapalli, and Sanjay G. Rao , “A Systematic Approach for Evolving VLAN Designs”, IEEE INFOCOM, 2010.
7. https://www.cisco.com/c/en/us/td/docs/ios/wlan/configuration/guide/15_1/wl_15_1_book/wi_cfg_vlans.pdf
8. Reference: Xin Sun, Yu-Wei E. Sung, Sunil D. Krothapalli, and Sanjay G. Rao , “A Systematic Approach for Evolving VLAN Designs”, IEEE INFOCOM, 2010.
9. Reference: Xin Sun, Yu-Wei E. Sung, Sunil D. Krothapalli, and Sanjay G. Rao , “A Systematic Approach for Evolving VLAN Designs”, IEEE INFOCOM, 2010.
10. Reference: Xin Sun, Yu-Wei E. Sung, Sunil D. Krothapalli, and Sanjay G. Rao , “A Systematic Approach for Evolving VLAN Designs”, IEEE INFOCOM, 2010.
11. https://www.cisco.com/c/en/us/td/docs/ios/wlan/configuration/guide/15_1/wl_15_1_book/wi_cfg_vlans.pd