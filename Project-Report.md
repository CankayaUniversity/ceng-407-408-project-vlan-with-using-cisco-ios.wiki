**ÇANKAYA UNIVERSITY **
**FACULTY OF ENGINEERING**
**COMPUTER ENGINEERING DEPARTMENT**

**Project Report**

**CENG 407**
Innovative System Design and Development I

**DESIGN AND IMPLEMENTATION OF A VIRTUAL LOCAL AREA NETWORK WITH USING CISCO OPERATING SYSTEM**

Özde ÖZAŞ
201311043
Buğra YILMAZ
201311061 
Esra Nur YÜCEL
201311063

Advisor: Sibel TARIYAN ÖZYER

**List of Figures**
Figure 1: An example of VLAN as Logically Defined Networks
Figure 2: Network Diagram
Figure 3: Prototype 1
Figure 4: All Sprints of the Project on the Table
Figure 5: Internet Management Use Case
Figure 6: Configure Management  Use Case
Figure 7: VOIP Management  Use Case
Figure 8: An example of VLAN
Figure 9: The Gantt Chart of Work Plan
Figure 10: Class Diagram of Simulacrum Project
Figure 11: Architecture Design of Simulation
Figure 12: Prototype of VLAN Project with using Cisco Operating System
Figure 13: Trunk link between two VLAN aware bridges
Figure 14: Access link between a VLAN-aware bridge and a VLAN-unaware device

<h2>Abstract</h2>
The purpose of this document is describing the and implementation of a Virtual Local Area Network with using Cisco Operating System. This design aims to design VLANs are commonly incorporated into network design making it easier for a network to support the goals of an organization. The project will cover how to code VLANs and VLAN trunks. It will also examine security considerations and strategies relating to VLANs and trunks, and best practices for VLAN implementation and design. This document includes detailed information about requirements of the project. It reflects the identified constraints and proposed software functionalities.

**Key words:**
Virtual Local Area Network (VLAN), Cisco Operating System

<h2>Özet:</h2>
Son yıllarda bulut bilişim, sosyal ağ teknolojileri ve İnternet üzerinden iletişim teknolojileri alanında hızlı bir büyüme yaşanmıştır. Bu nedenle, Ağ Mühendislerinin her geçen gün ihtiyaçları artmaktadır. Ağ performansı, bir kuruluşun üretkenliğinde önemli bir faktördür. Ağ performansını iyileştirmek için kullanılan teknolojilerden biri, büyük yayın alanlarının daha küçük alanlara ayrılmasıdır. Ağ Mühendisleri pahalı yönlendiricilere olan ihtiyacı azaltmak istiyorlar. Buna ek olarak, daha güvenli, trafiği en aza indiren veri iletimini istiyorlar. Vlan tasarımı, bu bulut bilgi işleminin, sosyal ağ teknolojilerinin ve ağlar arası iletişim teknolojilerinin eksikliği nedeniyle gelişmek için gerekli hale geldi. Yukarıdaki nedenlerden dolayı, bu projede bir sanal yerel ağ (VLAN) araştırılacak ve uygulanacaktır. Bu çalışmada Cisco İşletim Sistemi kullanarak bir Sanal Yerel Ağı oluşturulacaktır. Bu tasarım, VLAN'ların bir ağın bir organizasyonun hedeflerini desteklemeyi kolaylaştıran ağ tasarımına dahil edilmesini tasarlamayı amaçlar. Proje, VLAN'ların ve VLAN kanallarının nasıl kodlanacağını kapsar. Ayrıca projede, VLAN'ların gövdelerine ilişkin güvenlik konuları ve stratejileri ile VLAN tasarımı için en iyi uygulamalar yer alır. Tanımlanan kısıtlamaları ve önerilen yazılım işlevlerini yansıtır.

**Anahtar Kelimeler:**
Sanal Yerel Ağı, Ağ performansı, Cisco İşletim Sistemi, Sosyal Ağ Teknolojileri 

<h1>1. Introduction</h1>
Using VLAN technology, logical networks are created on the devices that support this technology. Cisco IOS (Internetworking Operating Systems) and Packet Tracer Simulation program will be used to coding the switches and network design in this project.

<h2>1.1 Motivation</h2>
We are a group of students in computer engineering department who are interested in social networking technologies and internetworking technologies. As a group, we have taken the course of internetworking, computer network and data communications for a better understanding in Network management. We aimed to design VLAN that make easy to create and administration of logical groups which can communicate among themselves in this project. We have used the Cisco IOS (Internetworking Operating Systems) and Packet Tracer Simulation program were used to coding the switches and network design in this project. So in order to increase our knowledge in this field, we have researched cloud technologies and buffer overflow algorithms. For virtual local area network technologies, firstly we have install Packet Tracer Simulation which we can design vlan. We have read documents for how to design VLAN in Cisco Certified Network Associate Study Guide.

<h2>1.2 Problem Statement</h2>
The organizations of the designs can change frequently and in this case we have to adapt the changing organizations of these designs. Reconfiguring the devices, unplug the devices and carry them is difficult. Redesigning or reconfiguring is vulnerable. Errors can lead to network interruptions. We want to reduce CPU overhead on devices by reducing the number of devices reduce security risks by reducing the copies of frames sent and receive unnecessarily. Due to problems, the organization (design) must be flexible, efficient cost, more secure, minimize traffic etc.  We need to design that incorporated into network design making it easier for a network to support the goals of an organization.

<h2>1.3 Background or Related Work</h2>
Hubs, switches and routers. They are most important devices for network designing. Hubs were using in early 10BASE-T networks in 90’s. In the following years switches are using in networks instead of hubs even today. Switches are connect end devices in same network and using for frame switching in networks. Routers have been using in networks from the beginning. They are routing packets between different networks. Also that two device is the name resource of Cisco’s number one topic, Routing and Switching.

LAN technology was a main technology in networks; However, network engineers realized, LAN technology with time. IEEE developed a new network technology can be used together with LANs. That technologs' name is VLAN. 
Association’s developed many standards, protocols and technologies used with routers and switches during this time period. One of these technologies is Virtual LAN (VLAN) and its protocols.

VLAN as Logically Defined Networks. Using VLAN technology, logical networks are created on the devices that support this technology. [1] A VLAN is a switched network that is logically segmented, by functions, project teams, or applications rather than on a physical or geographical basis. Cisco IOS (Internetworking Operating Systems) and Packet Tracer Simulation program will be used to coding the switches and network design in this project. 

1.4 Solution Statement
In this section, we will share our solutions to the problems that are mentioned in section of Problem Statement. 
To solve this problem, we have come to conclusion that we need to use logical grouping of network users and resources on a local area network (LAN). In other words, VLAN that make easy to create and administration of logical groups which can communicate among themselves. We aim to describing and implementation of a Virtual Local Area Network with using Cisco Operating System. This design aims to design VLANs are commonly incorporated into network design making it easier for a network to support the goals of an organization. It will also examine security considerations and strategies relating to VLANs and trunks, and best practices for VLAN implementation and design. Instead of all problems, we can use VLANs to reconfigure. This technology(VLAN) allows the reduce CPU overhead on devices by reducing the number of devices reduce security risks by reducing the copies of frames sent and receive unnecessarily. Also another security advantage is VLANs keep important data inside VLAN, hosts who in other VLANs can’t see any data from other VLANs even if in same campus LAN. Network engineers are more flexible to design networks with VLANs.

1.5 Contribution
IEEE developed a new network technology can be used together with LANs. That technologs' name is VLAN. Now we look at difference between LANs and VLANs. Difference can be summarized as:
* VLANs have better performance than LANs.
* In VLANs, Network administration work is less when compared to LANs. LANs require physical administration as the need for recabling, the location of the user changes, reconfiguration of routers, addressing the new station and hubs arises.
* VLANs reduce the need for expensive routers. Thus, the vlan reduces the cost.
* Data transmission is more secure on VLANs.
VLANs reduce latency, switches are used instead of routers unlike in traditional LANs,  VLAN creates broadcast domains and  VLANs can help to minimize  traffic. For example, if the broadcast traffic is meant for ten users, they can be placed on ten different VLANs which will in turn reduce the traffic.

2. Literature Search
This Literature includes detailed information about requirements of the project. It reflects the identified constraints and proposed software functionalities. While working on our project, we have compiled a database of literature that supports our work. Literature sources can include the following:



