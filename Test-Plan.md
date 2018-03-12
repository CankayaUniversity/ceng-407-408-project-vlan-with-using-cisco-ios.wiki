## CANKAYA UNIVERSITY
## FACULTY OF ENGINEERING
## COMPUTER ENGINEERING DEPARTMENT

### Test Plan, Test Design Specifications and Test Cases
<h4> Version 1 </h4>


### CENG 408
<h4> Innovative System Design and Development II </h4>

**Design and Implementation of a Virtual Local Area Network with using Cisco Operating System**

Özde ÖZAŞ
201311043
Buğra YILMAZ
201311061
Esra Nur YÜCEL
201311063

Advisor: Sibel Tarıyan Özyer

#### Table of Contents
- [1. INTRODUCTION](#-1-introduction-)
    - [1.1 Version Control](#-11-Version-Control-)
    - [1.2 Overview](#-12-Overview-)
    - [1.3 Scope](#-13-Scope-)
    - [1.4 Terminology](#-14-Terminology-)
    
- [2. FEATURES TO BE TESTED](#-2-FEATURES-TO-BE-TESTED-)
    - [2.1 Network](#-21-Network-)    
    - [2.2 Virtual Local Area Network](#-22-Virtual-Local-Area-Network-)
    - [2.3 Devices](#-22-Devices-)
     
- [3. ITEM PASS/FAIL CRITERIA](#-3-ITEM-PASS/FAIL-CRITERIA-)
    - [3.1 Exit Criteria](#-31-Exit-Criteria-)
  
- [4. REFERENCES](#-4-REFERENCES-)

- [5. TEST DESIGN SPECIFICATIONS](#-5-TEST-DESIGN-SPECIFICATIONS-)
    - [5.1 Version Control](#-11-Version-Control-)
    - [5.2 Overview](#-12-Overview-)
    - [5.3 Scope](#-13-Scope-)

- [6. DETAILED TEST CACES](#-6-DETAILED-TEST-CACES-)
    - [6.1 Network](#-11-Network-)
    - [6.2 Vlan](#-12-Vlan-)
    - [6.3 Devices](#-13-Devices-)

<h2> 1. INTRODUCTION </h2>

<h3> 1.1 Version Control </h3>

![version control](https://i.hizliresim.com/Z9RlOg.png)

<h3> 1.2 Overview </h3>

The use case of Design and Implementation of a Virtual Local Area Network with using Cisco Operating System users namely network engineer and user which had been determined in SRS document will be tested.

<h3> 1.3 Scope </h3>

This document encapsulates the test plan of the use cases, test design specifications and the test cases correspond to test plan.

<h3> 1.4 Terminology </h3>

![terminology](https://i.hizliresim.com/A1PjX7.png)

![devamı](https://i.hizliresim.com/bBRPpV.png)

<h2> 2.FEATURES TO BE TESTED </h2>

This section lists and gives a brief description of all the major features to be tested. For each major feature there will be a Test Design Specification added at the end of this document.

In our project, we designed a total of 8 virtual local area networks. VLANs are named:

* Vlan1 is default Vlan.
* Vlan2 & Vlan3 are basic Vlan.
* Vlan4 is a wireless Vlan.
* Vlan5 is a VOIP Vlan.
* Vlan6 is a VOIP data Vlan.
* Vlan90 is a native Vlan.
* Vlan99 is a management Vlan.

### VLAN-1 (Default Vlan)

The virtual switch supports the each it of these VLAN types. The purpose of each is to assist in the management of VLAN assignments and traffic flow through the virtual switch.

Cisco switches always have Vlan1 that the default Vlan. We can't change or delete the default VLAN, it is mandatory.

### VLAN-90 ( Native Vlan)

The native VLAN is the only VLAN which is not tagged in a trunk. In other words, native VLAN frames are transmitted unchanged. Native Vlan traffic traverse untagged. There is no tagging.

### VLAN-99 ( Management Vlan)

Management VLAN is used for managing the switch from a remote location by using protocols such as telnet, SSH, SNMP, syslog etc. It is used to support remote connections from network administrators. Normally the Management VLAN is VLAN 1. But you can use any VLAN as a management VLAN. 

### VLAN-2 & VLAN-3 (Basic Vlan)

Basic VLANs is defined Networks for making easy to create and administration of logical groups which can communicate among themselves.

### VLAN-4 Wireless VLAN

The basic wireless components of a VLAN consist of an access point and a client associated to it through wireless technology. The access point is physically connected through a trunk port to the network VLAN switch on which the VLAN is configured. The physical connection to the VLAN switch is through the access point Ethernet port. 

### VLAN-5 VOIP VLAN

The voice VLAN feature enables access ports to carry IP voice traffic from an IP phone.

### VLAN-6 VOIP DATA VLAN

The VOIP Data VLANs use hubs between phones to connect cables. In other words, it behaves like any other VLAN but can be connected to the phone.

<h3> 2.1 Network </h3>

Network Engineer can connect and exit from the system. In addition to this, admin can configure network devices and exit from the system. Network engineer can IP phone call, regular phone call, end call, change user settings, change device settings and shutdown phone connection in the system. Network engineer can change user settings, change device settings, assign IP address to IP phones, assign phone number to IP phones, shutdown connections and exit from the system. Engineer must have and start the IP Phone. Network engineer must connect network device configuration interface.

<h3> 2.2 Virtual Local Area Network </h3>

This part includes test cases and test plan of VLAN. In our project, we designed a total of 8 virtual local area networks. Network engineer can attend to VLAN and exit from the system. Engineer and management can attend to VLAN, create VLAN, change VLAN name, delete VLAN, add interface to VLAN, delete interface to VLAN, create bridges between VLANs, shutdown all connections and exit from the system.

![cisco](https://i.hizliresim.com/QVGjjy.jpg)

Figure 1:  95% of the test cases passed of VLAN Project with using Cisco Operating System


<h3> 2.3 Devices </h3>

The switches support the each it of these VLAN types. The purpose of each is to assist in the management of VLAN assignments and traffic flow through the virtual switch. Network engineer must start the device which has internet connection. Network engineer must connect network device configuration interface. Network engineer can connect the network device and configuredevice by Command Line Interface

<h2> 3. ITEM PASS/FAIL CRITERIA </h2>

<h3> 3.1 Exit Criteria </h3>

* 100% of the test cases are executed
* 95% of the test cases passed
* All High and Medium Priority test cases passed

<h2> 4. REFERENCES </h2>

[1] Reference: Xin Sun, Yu-Wei E. Sung, Sunil D. Krothapalli, and Sanjay G. Rao , “A Systematic Approach for Evolving VLAN Designs”, IEEE INFOCOM, 2010.

[2] R. Mahajan, D. Wetherall, and T. Anderson, “Understanding BGP misconﬁguration,” in Proc. ACM SIGCOMM, Aug. 2002.

[3] https://www.cisco.com/c/en/us/support/docs/switches/catalyst-3750-series-switches/45002-intervlan3750-45002.html

[4] http://ieeexplore.ieee.org/document/8093390/

<h2> 5. TEST DESIGN SPECIFICATIONS </h2>

<h3> 5.1 Network </h3>

<h4> 5.1.1 Subfeatures to be tested </h4>

<h5> 5.1.1.1 Device Connection </h5>

Network Engineer can write command “show status” in Command Line Interface. After command entered, a CLI display which connected all devices include routers in network.

<h5> 5.1.1.2 Package Send </h5>

Network Engineer can write command “ping ***.***.*.* (IP Address)” in Command Prompt of OS. After command entered, a Command Prompt display package sending operation.

<h5> 5.1.1.3 IP Phone Call </h5>

Network Engineer can enter the number on IP Phone. After number entered, anIP Phone which called must ring.

<h5> 5.1.1.4 Dynamic IP Control </h5>
Network Engineer can write command “ip config” in Command Prompt of OS. After command entered, a Command Prompt display IP information of device.

<h3> 5.2 VLAN </h3>

<h4> 5.2.1 Subfeatures to be tested </h4>

<h5> 5.2.1.1 Device Connection </h5>

Network Engineer can write command “show status” in Command Line Interface. After command entered, a CLI display which connected all devices in VLAN.

<h5> 5.2.1.2 Package Send </h5>

Network Engineer can write command “ping ***.***.*.* (IP Address)” in Command Prompt of OS. After command entered, a Command Prompt display package sending operation. IP Address must in same VLAN.

<h5> 5.2.1.3 Security </h5>

Network Engineer have to shut down the router device in network. After that, engineer can write command “ping ***.***.*.* (IP Address)” in Command Prompt of OS. After command entered, a Command Prompt display must successful package sending operation in same VLAN.

<h3> 5.3 Devices </h3>

<h4> 5.3.1 Subfeatures to be tested </h4>

<h5> 5.3.1.1 Router Control </h5>

Network Engineer can write command “show status” in Command Line Interface of Router. After command entered, a CLI display router’s status and connected all devices of router.

<h5> 5.3.1.2 Switch Control </h5>

Network Engineer can write command “show status” in Command Line Interface of Switch. After command entered, a CLI display switch’s status and connected all devices of router.

<h5> 5.3.1.3 User Device Control </h5>

Network Engineer can write command “ping ***.***.*.* (IP Address)” in Command Prompt of OS. After command entered, a Command Prompt display package sending operation.

<h5> 5.3.1.4 Management Device Control </h5>

Network Engineer can write command “telnet ***.***.*.* (IP Address of Switch)” in Command Prompt of OS. After command entered, a Command Prompt display CLI of Switch.

<h2> 6. Detailed Test Cases </h2>

<h3> 6.1  Network </h3>

![network1](https://i.hizliresim.com/D7qaky.png)

![network2](https://i.hizliresim.com/oOl1Yq.png)

![network3](https://i.hizliresim.com/Lb0LpJ.png)

![network4](https://i.hizliresim.com/dOER2L.png)

<h3> 6.2 VLAN </h3>

![vlan1](https://i.hizliresim.com/dOER0V.png)

![vlan2](https://i.hizliresim.com/76Z4MW.png)

![vlan3](https://i.hizliresim.com/lORVjX.png)

<h3> 6.3 Devices </h3>

![d1](https://i.hizliresim.com/Z9R0EV.png)

![d2](https://i.hizliresim.com/qGnrWd.png)

![d3](https://i.hizliresim.com/D7qayo.png)

![d4](https://i.hizliresim.com/oOl16X.png)

![d5](https://i.hizliresim.com/0EAQGY.png)


