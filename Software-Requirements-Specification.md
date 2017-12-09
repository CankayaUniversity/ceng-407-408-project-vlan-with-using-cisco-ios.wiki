## Design and Implementation of a Virtual Local Area Network with using Cisco Operating System

### Özde ÖZAŞ-201311043,  Buğra YILMAZ-201311061, Esra Nur YÜCEL-201311063
### 27/11/2017

<div>
   <h4>Table of Contents</h4>
   <ul>
      <li>
         <a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#1-introduction">1 Introduction</a>
         <ul>
            <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#11-purpose">1.1 Purpose</a></li>
            <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#12-scope-of-project">1.2 Scope of Project</a></li>
            <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#13-glossary">1.3 Glossary</a></li>
            <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#14-overview-of-the-document">1.4 Overview of the Document</a></li>
         </ul>
      </li>
      <li>
         <a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#2-overall-description">2 Overall Description</a>
         <ul>
            <li>
               <a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#21-product-perspective">2.1 Product Perspective</a>
               <ul>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#211-development-methodology">2.1.1 Development Methodology</a></li>
               </ul>
            </li>
            <li>
               <a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#22-user-characteristic">2.2 User Characteristic</a>
               <ul>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#221-participants">2.2.1 Participants </a></li>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#222-admin">2.2.2 Admin</a>
               </ul>
            </li>
         </ul>
      </li>
      <li>
         <a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#3-requirements-specification">3 Requirements Specification</a>
         <ul>
            <li>
               <a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#31-external-interface-requirements">3.1 External Interface Requirements</a>
               <ul>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#311-user-interfaces">3.1.1 User Interfaces </a>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#312-hardware-interfaces">3.1.2 Hardware Interfaces</a></li>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#313-software-interfaces">3.1.3 Software Interfaces </a></li>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#314-communications-interfaces">3.1.4 Communications Interfaces</a></li>
               </ul>
            </li>
            <li>
               <a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#32-functional-requirements">3.2 Functional Requirements</a>
               <ul>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#321-internet--management-use-case">3.2.1 Internet Management Use Case </a></li>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#322-configure-management-use-case">3.2.2 Configure Management Use Case</a></li>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#323-voip-management-use-case">3.2.3 VOIP Management Use Case </a></li>
               </ul>
            </li>
            <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#33-performance-requirement">3.3 Performance Requirement</a></li>
            <li>
               <a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#34-software-system-attributes">3.4 Software System Attributes</a>
               <ul>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#341-portability">3.4.1 Portability</a></li>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#342-performance">3.4.2 Performance</a></li>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#343-usability">3.4.3 Usability</a></li>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#344-adaptability">3.4.4 Adaptability</a></li>
                  <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#345-scalability">3.4.5 Scalability</a></li>
               </ul>
            </li>
            <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#35-safety-requirement">3.5 Safety Requirement</a></li>
         </ul>
      <li><a href="https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#4-references">4 References </a></li>
   </ul>
</div>

### List of Figures
* [Figure 1 : An example of VLAN as Logically Defined Networks](https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#-)
* [Figure 2 : Network Diagram](https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#-1)
* [Figure 3 : Design of Prototype 1](https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#-2)
* [Figure 4 : All Sprints of the Project on the Table](https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#-3)
* [Figure 5 : Internet Management Use Case](https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#-4)
* [Figure 6 : Configure Management Use Case](https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#-5)
* [Figure 7 : VOIP Management Use Case](https://github.com/CankayaUniversity/ceng-407-408-project-vlan-with-using-cisco-ios/wiki/Software-Requirements-Specification#-6)

## 1. INTRODUCTION

### 1.1 Purpose

The purpose of this document is describing the and implementation of a Virtual Local Area Network with using Cisco Operating System. This design aims to design VLANs are commonly incorporated into network design making it easier for a network to support the goals of an organization. The project will cover how to code VLANs and VLAN trunks. It will also examine security considerations and strategies relating to VLANs and trunks, and best practices for VLAN implementation and design. This document includes detailed information about requirements of the project. It reflects the identified constraints and proposed software functionalities. Moreover, the SRS document explains how participants interact with the simulation. 

### 1.2 Scope of Project

In recent years there has been rapid growth in cloud computing, social networking technologies and internetworking technologies. Therefore, the need is increasing with each passing day that the Network Engineers all over the world. Network performance is an important factor in the productivity of an organization. One of the technologies used to improve network performance is the separation of large broadcast domains into smaller ones. Network Engineers want to reduce the need for expensive routers. In addition to this,they want to  data transmission that is more secure,minimize traffic. The project has become necessary to develop due to lack of these cloud computing, social networking technologies and internetworking technologies. Because of the above reasons, A virtual local area network (VLAN) will be investigated and applied in this project.

The purpose of this project is to design VLAN that make easy to create and administration of logical groups which can communicate among themselves. VLAN as Logically Defined Networks. <h5> </h5>

### ![An example of VLAN as Logically Defined Networks ](https://camo.githubusercontent.com/8abccd811f5ea81253c0d4169889c635a58eb031/68747470733a2f2f7777772e636973636f2e636f6d2f632f64616d2f656e2f75732f74642f692f3030303030312d3130303030302f31353030312d32303030302f31363530312d31373030302f31363735312e70732f5f6a63725f636f6e74656e742f72656e646974696f6e732f31363735312e6a7067)

_Figure 1: shows an example of VLAN as Logically Defined Networks. There are 3 separate departments: engineering, marketing and accounting departments. Each department is assigned to another VLAN._

Using VLAN technology, logical networks are created on the devices that support this technology. Cisco IOS (Internetworking Operating Systems) and Packet Tracer Simulation program will be used to coding the switches and network design in this project. This technology(VLAN) allows the reduce CPU overhead on devices by reducing the number of devices reduce security risks by reducing the copies of frames sent and receive unnecessarily.Also another security advantage is VLANs keep important data inside VLAN, hosts who in other VLANs can’t see any data from other VLANs even if in same campus LAN.Network engineers are more flexible to design networks with VLANs. Engineers can create VLANs by campus LAN requirements.Problems in one VLAN don’t effect all campus LAN and can solve quickly within inoperative VLAN.This project creates opportunities such as flexible, efficient cost, more secure,minimize traffic etc.
### ![Network Diagram](https://www.cisco.com/c/dam/en/us/support/docs/switches/catalyst-3750-series-switches/45002-intervlan3750-45002a.gif)

_Figure 2: Network Diagram. This project is an example that uses the network setup shown in the diagram above._

References
1. [Network Diagram](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-3750-series-switches/45002-intervlan3750-45002.html)

### 1.3 Glossary

| Command | Description |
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

### 1.4 Overview of the Document

The second part of the document describes functionalities of a Virtual Local Area Network : describing the and implementation of a Virtual Local Area Network with using Cisco Operating System. This design aims to design VLANs are commonly incorporated into network design making it easier for a network to support the goals of an organization. Informal requirements are described and it is a context for technical requirement specification in the Requirement Specification chapter.

## 2. OVERALL DESCRIPTION

### 2.1 Product Perspective

Virtual Local Area Network Project is  defined Networks for  making easy to create and administration of logical groups which can communicate among themselves. In our Virtual Local Area Newtwork Project, _Figure 3_ explains that there are  6 different types of VLANs. with a total of 8 VLANs created.

Created virtual local networks;
* VLAN-1:  Default VLAN
* VLAN-2 & 3 Basic VLAN
* VLAN-4: Wireless VLAN
* VLAN-5: VOIP VLAN
* VLAN-6: VOIP Data VLAN
* VLAN-99: Management VLAN

### ![Design of a Virtual Local Area Network](https://i.hizliresim.com/LOq16V.jpg)

_Figure 3:  Design of Prototype 1_

### 2.1.1. Development Methodology

For developing the project, we are using Scrum which is an agile software development process. There are some advantages of Scrum. The essence of each Sprint is the same, but it is divided into various sub-branches that differ in their process. It is aimed primarily at developing important requirements for the project. Scrum provides an environment that allows to build up a strong team. We define a 'goal' each time and every time, we do try to reach it together. Scrum shows the overall scenery of our on-going project. After every sprint, we have a new release which provides  the chance to try newly implemented components of the product (continuous integration). [4] _Figure 4_ represents four sprints of the project on the table. We schedule meetings every week and we discuss about both the implemented components and the future ones. Development team should have a daily meeting every morning which should be maximum 15 minutes. With this daily meeting, everybody knoweach other’s tasks. This meeting is an opportunity for the Scrum Team to develop itself. We can reduce the risk of conflicts and this makes development faster.It is better to show everything you’ve got and make the best of the feedback you get.Sometimes we change our components because there can be misunderstandings, but if youare working with Scrum, change is the norm and you have to tolerate changes which prevents future too large changes. Scrum is the most suitable methodology for the project.
### ![All Sprints of the Project on the Table](https://i.hizliresim.com/yzO4ML.jpg)

_Figure 4:  All Sprints of the Project on the Table_


### 2.2 User Characteristic

<h4>2.2.1. Participants</h4>	
* Participant must be a client of any VLAN.
* Participant must connect to Internet.
* Participant must have knowledge of networking softwares in computer OS.
* Participant must have knowledge of network equipments on computer hardware.

<h4>2.2.2. Admin</h4>
* Admin must be administrator of network.
* Admin must read and understand English language.
* Admin must know how to use a computer.
* Admin must know how to remoted or wired connect to Cisco Network devices.  
* Admin must have knowledge of configure Cisco Network devices 
* Admin must know VLAN creating techniques.


## 3. REQUIREMENTS SPECIFICATION

### 3.1 External Interface Requirements

<h4>3.1.1. User interfaces</h4>

The user interface will be worked any type of OS. Terminal which is most basic management tool of all OS and main interface of Cisco Network devices. 

<h4>3.1.2. Hardware interfaces</h4>

The configuration requires personel computer which have connection with Cisco Network devices. That connection can be provided with wired media (console cable) or remote connection (Telnet or SSH).

<h4>3.1.3. Software interfaces</h4>

There are no external software interface requirements.

<h4>3.1.4. Communications interfaces</h4>

There are no external communications interface requirements.

### 3.2 Functional Requirements

<h4>3.2.1. Internet  Management Use Case</h4>

**Use Case:**
* Connect
* Configure as Admin
* Exit
 
Diagram:
### ![Internet Management Use Case](https://i.hizliresim.com/V3Jv7j.jpg)

_Figure 5: Internet Management Use Case_

**Brief Description:**
In Internet Management diagram (_Figure 3_) explains the basic operations which is related to entering system of participant and admin. Participant and admin are able to use the following function: Exit. Apart from these, participant can also use the Connect function and Admin can use the Configure as Admin functions.

**Initial Step by Step Description:**
1. Participant shall connect the Internet without configure.
2. Admin shall configure to the system using password.
3. If the password is invalid for the admin name, admin should re-login.
4. Admin and Participant can exit from the connection.

<h4>3.2.2. Configure Management Use Case</h4>

**Use Case:**
* Attendance VLAN
* Create VLAN
* VLAN name Change
* Delete VLAN
* Add Interface to VLAN
* Delete Interface to VLAN
* Create Bridges Between VLANs
* Shutdown all Connections
* Exit

Diagram:
### ![	Configure Management Use Case ](https://i.hizliresim.com/nJqLDB.jpg)

_Figure 6: Configure Management  Use Case_

**Brief Description:**
_Figure 4_ shows Configure Management use case diagram. When participant entered network within the system, he/she must attend one of VLANs and Exit Internet. Admin can configure functions of Create VLAN, VLAN Name Change, Delete VLAN, Add Interfaces to VLAN, Delete Interfaces to VLAN, Create Bridges between VLANs, Shtdown All Connections and Exit in Configure Management system.

**Initial Step-By-Step Description:**
1. If participant connect the Internet, he/she attend the one of VLANs.
2. If participant shutdown own computer or connection, he/she exit the VLAN which connected.
3. If Admin open connection with device, he/she reach the Commond Line Interface of device.
4. If Admin want to configure functions of device, he/she login with password initially.
5. If Admin want to create new VLAN, he/she enter configuration interface with password and must enter number of new VLAN.
6. If Admin want to change name of VLAN, he/she enter "name (chosen name)" command in VLAN-configuration interface.
7. If Admin want to delete one of VLANs, he/she enter "no vlan (#vlan)" command in VLAN-configuration interface.81. If Admin want to add new participants to one of VLANs, he/she enter "switchport access vlan 4" command in interface-configuration interface.
9. If Admin want to delete participants to one of VLANs, he/she enter "no interface vlan (#vlan)" command in interface-configuration interface.
10. If Admin want to create bridges between VLANs, he/she build a trunk link between router and switches which include selected VLANs.
11. If Admin want to shutdown all connections, he/she enter "shutdown" command for all interfaces in interface-configuration interface.
12. If Admin shutdown own computer or connection, he/she exit the VLAN which connected.

<h4>3.2.3. VOIP Management Use Case</h4>

**Use Case:**
* IP Phone Call
* Regular Phone Call
* Call Ending
* User Settings
* Device Settings
* Assign IP Address
* Assign Phone Number
* Shutdown Connection
* Exit

Diagram:
### ![VOIP Management  Use Case](https://i.hizliresim.com/1GAMo5.jpg)

_Figure 7: VOIP Management  Use Case_


**Brief Description:**
_Figure 7_ shows VoIP Management use case diagram. Diagram explains basic operations which are related to VoIP network of participant and admin. Participant and admin are able to use the following functions: User Settings, Device Settings and Shutdown Connection. Apart from these, participant can also use the IP Phone Call, Regular Phone Call, Call Ending and Admin can use Assign IP Address, Assign Phone Number and exit functions.

**Initial Step-By-Step Description:**
1. If participant want to IP Phone Call, he/she call any IP Phone Number in VLAN.
2. If participant want to Regular Phone Call, he/she call any telephone number.
3. If participant want to Call Ending, he/she put handset to handset place or push the handset button manually.
4. If participant want to reach user settings, he/she push settings button, next user settings button in main menu.
5. If participant want to reach device settings, he/she push settings button, next device settings button in main menu.
6. If participant want to shutdown connection, he/she disconnect network media on hub which embedded back of IP Phone.
7. If Admin want to change user settings, he/she enter Router’s Telephony Service Configuration and configure user settings of IP Phone.
8. If Admin want to change device settings, he/she enter Router’s Telephony Service Configuration and configure device settings of IP Phone.
9. If Admin want to Assign IP Address to IP Phone, he/she enters Router’s Telephony Service Configuration and assigns IP address to IP Phone.
10. If Admin want to Assign Phone Number to IP Phone, he/she enters Router’s Telephony Service Configuration and assigns Phone Number to IP Phone.
11. If Admin want to shutdown connection, he/she enter "shutdown" command for IP Phone interface in switch interface-configuration interface.
12. If Admin shutdown own computer or connection, he/she exit the all devices which connected.

### 3.3 Performance Requirement

Minimum requirement for attend to VLAN is any device which have internet connection.

### 3.4 Software System Attributes

<h4>3.4.1. Portability</h4>
There is no portability requirement.

<h4>3.4.2. Performance</h4>

* VLANs increase the connection speed of all network.
* VLANs are provide more secure connections for networks
* VLANs are decrease CPU overhead of network devices.	

<h4>3.4.3. Usability</h4>
There is no usability requirement.

<h4>3.4.4. Adaptability</h4>

* VLANs created with very basic logic for Cisco Network devices in this project.
* Commands can adaptable easily for non-Cisco Network devices.

<h4>3.4.5. Scalability</h4>

* Networks have scability for VLANs. Admin can create 1-4096 VLANs in one Network.
* Also he/she can delete any VLAN except VLAN 1.
* VLANs have scability. Admin add or delete interfaces as network allows.

### 3.5 Safety Requirement
There is no safety requirement.
	
## 4. REFERENCES
1. https://www.cisco.com/c/en/us/support/docs/switches/catalyst-3750-series-switches/45002-intervlan3750-45002.html
2. S. Al-Zaghir, S. T. Özyer and M. Al-Dagdoog, "Recruitment of security features for securing VTP3 domain in campus environment," Computer Science and Engineering (UBMK), 2017 International Conference on, 2017, Antalya, Turkey, October 5-8, 2017. Available: http://ieeexplore.ieee.org/document/8093390/