
# Design and Implementation of a Sensor Network
###                Haluk Mesut MERCİMEK, Buse BİÇER and Taylan ERSEN
###                Department of Computer Engineering, Cankaya University 
###                26.11.2017	
# Abstract                       
In electronic applications, the system that performs the sensing process is called the sensor. Internet of Thing (IOT) are data networks that are created by objects communicating with each other through certain protocols without human intervention. This paper includes programming, configuration, management and troubleshooting of sensor networks.
# 1.Introduction
As of the end of 2016, approximately 6.4 billion to 9 billion devices, excluding smartphones, tablets and computers, are estimated to be connected internete. This number is estimated at about 17.6 billion when all devices are included. By 2020, 30 billion devices are expected to be found in the number of devices that have been developed to monitor and control each one.With IoT, many industrial devices are connected to each other. This communication network is developing in direct proportion to the sensor market. It is predicted that about  1 trillion sensors will be deployed each year in the next  10 years and about 45 trillion sensors will be connected to the network in 20 years.Intelligent sensors represented only a small part of the IoT, but without them IoT could not be present either. Intelligent sensors play a crucial role in data distribution, are an important activator for many new applications, and bring more connectivity and analytics to the Internet chain of objects. In addition to sensors, radio frequency identification (RFID) tags and readers are often used in IOT applications.This paper includes programming, configuration, management and troubleshooting of sensor networks. Internet of Thing (IoT) device configuration has been supported by Cisco Packet Tracer 7.0. Smart things will be investigated and used in this project to design and implementation of the sensor networks.
# 2.Sensor Types
**Ultrasonic sensors:** Designed for contactless sensing of solid and liquid objects. These sensors are used for a variety of functions from monitoring the water level in a tank to detecting fluid proximity to fluid recognition / concentration. Ultrasonic sensors have become an indispensable element for IoT product development and are widely used to create intelligent linked products (such as intelligent trash cans). These sensors are designed to produce high frequency sound waves and receive the reflected echo from the target. These sensors are used in a wide range of applications where it is not important to determine colors, surface texture or transparency.

**Liquid identification sensors:** Includes changes in the speed of sound propagation between different fluids. The sensor measures the ToF (time of flight) value of a known distance. This value can be analyzed by comparing it with the lookup table values used to define the liquid.

**Light sensors:** Can be considered in the proximity sensor category. It is a simple sensor that changes the voltage of the photoresistor or photovoltaic batteries in parallel with the amount of light detected.

**Color sensors:** The different colors are reflected at different intensities. For example, the orange color reflects a larger amount of red light than the green color. They can be used to detect the presence of an object with a particular color, or to detect objects or surfaces.

**Touch sensors:** Can be included in the proximity sensors category and is designed to sense objects in direct contact or at a small distance.

**Infrared sensors:** Infrared sensor and stripe control system measures the IR light transmitted through the IR LED to find objects in the medium. It is commonly used to create intelligent products on the Internet of objects that use sensors such as infrared sensors, proximity sensors, motor control and level sensors. These sensors can find a wide range of industrial applications from military products to consumer goods. Infrared sensors are also used to create a range of intelligent products such as heart rate and fitness monitors, security alarm circuits and smart toys. Such a sensor is very popular in navigation applications such as object avoidance, distance measurement, or line-following applications. It is very sensitive to infrared lights and sunlight. This means that IR sensors can be used with high sensitivity in low light areas.

**Sonar sensors:** Primarily used in navigation applications for object detection. Such a sensor is so expensive that it takes place in projects with large budgets. These sensors with high performance are used in underground or submersible robot applications.

**Laser sensors:** Used to track and detect a long-distance target with laser light. Laser sensors are very sensitive and very expensive at the same time

# 3.Sensor Technologies
In the typical architecture of a wireless sensor, five component. These are the power supply, memory unit, sensing unit, processing unit and communication unit. The sensing unit may comprise more than one sensor and an analogue digital converter (ADC). Sensors information such as acceleration, heat, pressure, humidity are the hardware units that measure. Analog information measured by the sensors is converted to digital information by the ADC unit and transmitted to the processing unit. The processing unit consists of a micro controller and an internal memory. A transaction unit is a unit that manages how the node behaves, performs operations, and controls other components. The communication unit allows the wireless sensors to communicate with each other between the center node. The wireless transmission medium may be radio frequency, optical or infrared. In this section, each unit is examined separately.

## 3.1 Processing Unit

The process unit wireless sensor will do the work by communicating with other internal units receiving sensor information, storing necessary information in memory, communicating with other nodes, and carrying out related communication protocols.While units such as high performance processors, digital signal processors (DSP) can be used as a processing unit, they are generally not expected to be low energy consumption from wireless networks and very flexible to communicate with other devices and units.[1]Instead, microcontrollers will be a good choice to use on wireless networks due to their memory capacity, flexibility in communication with other devices, sleep mode for energy efficiency, and programmability. Examples of microprocessors and microcontrollers that can be used in wireless networks are given.
• Intel Strong ARM: Especially when used in PDAs and with KA
is used. SA-1100 model 206 MHz with 32 bit RISC architecture
it has a core at speed.
• Texas Instruments MSP 430: Texas Instruments offers all microcontrollers
under the definition of MSP-430. Developed for embedded systems
a micro-controller.
• Atmel ATmega: Atmel AT mega128L, 16-MHz speed with 8-bit RISC architecture
is a micro-controller. Use in embedded systems is suitable for general environmental conditions has an external interface that can be used.

## 3.2 Communication Unit

The communication unit is the unit that enables communication between the nodes. For communication optical (laser), infrared (IR), radio frequency (RF) etc. communication environments can be used.The communication unit is also selected according to the transmission environment to be used. Communication can be one-way and two-way. The task of the transceiver unit to receive the information from the unit and communicate it to the related party by using the physical medium to be communicated. In the same way, the signals coming from the transmission environment are demodulated and sent to the processing unit. Some characteristics of the transceiver unit to be selected for the wireless sensor node features. Service ability to top tiers, power consumption and energy efficiency, carrier frequency and multi-channel availability, state change times and energy, data rate, modulation, coding, transmission power control, noise factor, gain, receiver sensitivity, frequency and stability are taken into consideration. Many transceiver units have four operational states.
• **Transmit status:** The transmitter part of the transceiver is active and the transceiver is transmitting energy.
• **Receive status:** The receiver status is active.
• **Idle status:** The receiver-transmitter is ready to receive data but is not actively receiving data. In the event of an idle, many parts of the transceiver are active.
• **Sleep status:**  A state in which many important units of the transceiver wait indefinitely.
## 3.3 Detection Unit

[2]The sensor unit receives the information desired from the outside world and processes the information unit. There are two modules connected to the sensor module. These sensor and analog signals to digital signals. Sensors if necessary to classify.
### 3.3.1 Classification by Measured Sizes: Measured Sizes by Sensors 6 disassembly.
•**Mechanics:** Length, area, mass flow, force, momentum, pressure, speed,
acceleration, position, sound wavelength and intensity
•**Thermal:** Temperature, heat flow
•**Electrical:** Current, voltage, resistance, inductance, capacitance, dielectric coefficient, polarization, electric field strength and frequency
•**Magnetic:** Magnetic field strength, flux density, magnetic moment, magnetic permeability coefficient
•**Radiation:** Density, wavelength, polarization, phase, reflection, transmission
•**Chemical:** Concentration, amount of content, oxidation / reduction, reaction rate, PH value.
### 3.3.2 Classification according to output sizes:  
They are divided into analogue and numerically. Digital output sensors, which are alternatives to analog outputs, because they can communicate with each other.
### 3.3.3 Classification according to Feed Needs: 
Sensors need two classifiable.
• **Passive Sensors;** Without any external energy from the outside (feed chemical or physical values) size. An example of this type of sensor is termocouple (T / C) or thermal switch can be indicated.
• **Active Sensors;**  An external source of energy is needed for work they require. These sensors are typically used to measure weak signals.
## 3.4 Memory Unit

Random access memory is used as internal memory (RAM). From the sensor the information is borne by this memory from information from other nodes and the storage space that the processor needs to perform operations. However, RAM memories lose information on power failure. For this reason, the information that needs to be stored is stored in flash memory-like memories used as external memory. Program codes that determine the work and behavior of the wireless sensor are stored in ROM memory or EEPROM memories.
## 3.5 Power Source

Sensors have energy consumption due to sensing, data processing and communication. The energy required in the sensors is stored in the battery. Two types of batteries, rechargeable and non-rechargeable, are used. Today's sensors are being developed to be able to use renewable energy resources as well. The power supplies are limited and the sensors stay alive longer power management policies are used. There are two power management policies commonly used in peripherals;
• **Dynamic Power Management (DPM):**
System components that are not currently in use or inactive during sleep mode or off to save power.
• **Dynamic Voltage Scaling (DVS):**
The sensor it works by switching between power levels, depending on the current workload. The operating voltage of the sensor can be changed together with the frequency, it is possible to reduce them. [3]Especially in non-intensive studies, the voltage and frequency are reduced and less power is consumed.
# 4.PROTOCOLS USED IN WIRELESS SENSOR NETWORKS
In this section, wireless sensors can notify the information that they collect from the media and/or the protocols they use to communicate in order to receive the necessary commands from the center are given.

## 4.1 Wireless Sensor Networks in the Environment Access Protocols
### 4.1.1 Sensor MAC (SMAC)
[4]In a contention-based protocol, SMAC (Sensor MAC) wireless sensor networks energy consumption is recommended to reduce the most. SMAC does not consider delay sensitivity. For access, each node has equal precedence. [5] In addition, sensor nodes are taken to sleep mode at regular intervals to reduce energy usage to the minimum. Energy is used more efficiently because the nodes are often in sleep mode rather than listening to the network continuously. Synchronization is needed so that nodes can move together during listening and sleep periods. Knots should know the timing tables of all neighbor nodes before the listening and sleep timing.

For this, the sensor node takes care of two points when selecting its own timing table:
**1.** If the sensor node does not receive the SYNC message within a certain period of time, then they will release a SYNC packet indicating that they will go to sleep. (Synchronizer)
**2.** If the sensor node receives a SYNC packet before selecting its own schedule, and sends the SYNC packet indicating that it will fall asleep after (t-t1)
Although the S-MAC protocol uses energy more efficiently, the extra data on the network traffic and cause delay in wireless sensor networks with high traffic density due to constant sleep/rest schedule.
### 4.1.2 Energy-Sensitive DCF
DCF (Distributed Coordination Function), CSMA\CA protocol distributed coordination function. In the energy-sensitive DCF protocol, the sensor nodes send data packets after they receive the data in the transmission environment. If the packet to be sent is large, the energy consumption will be large, so the small pieces are separated and all parts are sent with a single RTS (Request To Send) -CTS (Clear To Send). An ACK packet is expected from the opposite party to check if the packet is received. If the expected ACK packet does not arrive, the data packet is sent again. If the ACK packet comes from the sensor node that sends the data packet, the data packet is removed from the queue and destroyed. Other sensor nodes turn off the radio transmission functions and go to sleep mode until the packet transmission is over, saving energy.
### 4.1.3 Timeout MAC (TMAC)
[6]The TMAC (Timeout MAC) protocol is a protocol recommended to overcome the problems inherent in variable-loaded traffic in the SMAC protocol. In this protocol, the constant sleep and working intervals in SMAC have been varied. In this way, productivity is ensured in delays. If the nodes do not communicate for a certain period of time (timeout) they go to sleep mode.
Periodic timed flooding of nodes, radio reception of any packets, the detection of the communication environment, the sensor node sending the data or the ACK packet, the active time (TA) is completed and the sleep mode is entered.
In cases where the same packet needs to be transmitted between many sensor nodes, problems may occur early in the TMAC protocol. Two solutions have been produced for this.
These;

**• Future Request To Send (FRTS)**

**• Full Buffer Priority**

A sensor node sends a FRTS packet when it receives a packet destined for another neighbor node. The sensor node that sends the first RTS packet does not send the packet immediately after receiving the CTS packet. It sends a DS packet instead. The DS and FRTS package collide. So the other nodes know that the channel is not empty. Communication between the sensor nodes is achieved.

### 4.1.4 EDSMAC
[7]It is called energy efficient and delay sensitive environment access control protocol. Another protocol used to reduce energy consumption and delays to the worst in wireless sensor networks is the EDSMAC protocol.TDMA based. In this protocol, the sensor nodes communicate with each other via the central node. The transmission time is divided into slots so that each sensor node sends out the packet of its own slot. More slots are allocated for delay-sensitive sensor nodes. Sensing nodes that are not delay sensitive to reduce energy consumption are periodically switched to sleep mode. Sensitive nodes that are sensitive to delay are also transmitting in the slot time of nodes that go into sleep mode. Thus, additional slots are allocated to the delay sensitive nodes. This feature reduces queuing and end-to-end delays in the tail, but increases energy consumption in the sensor node. In sleeping sensor nodes, energy consumption is reduced, along with queuing delays and delays from point to point.There are two types of nodes in the EDSMAC protocol, the sensor node and the central node.
•**EDSMAC Protocol Sensor Node Model:**  Wireless sensor network the sensor node generates a connection request packet and sends the connection to the central node.The central node sends a connection response packet to the sensor node to determine the slot to use. If the sensor node wants to send the prepared packet, the prepared packet is fetched in the data packet and thrown to the queue. If that slot is used, the sensor node is taken from the packet tail, sent to the destination, and the interrupt is set to the next time slot. If the slot does not belong to that sensor node, the interrupt is set to the next time slot without sending the packet. Packets in the queue in delay sensitive nodes may be in the slot request if they exceed the upper threshold value. For this, the central node is sent an additional slot request packet. The central node generates the additional slot reply packet and sends the packet informing the additional slot that the requesting sensor node has allocated it. Sensor nodes that do not have latency sensitivity are switched off to sleep mode by turning off their radio transmission functions at specific time intervals. Transmission is not possible in this case. But the packets coming from the generator are shredded and sent to the tail. When the sleep mode is over, transmission restarts.
•**EDSMAC Central Node:** Central node sensor node itself the sent connection evaluates by taking the request or additional slot packets. These every packet that arrives outside will be destroyed. Central node data packet the destination information of the package is checked first. Then get statistical information the package is sent to the relevant module. When the central node connection request packet arrives the slot table showing which terminal is used by the terminal is checked and the slot table for the first slot sensor node that is empty from the slot reserved for connection request is reserved for the node and the slot table is updated. As a result of this operation, the sensor node response packet the slot reserved for him is informed.If the central knob additional slot request package comes in the section reserved for additional slotting if there is an empty slot, the sensor is allocated to the node and the sensor node receives the additional slot reply packet sent. If there is no additional slot, a random slot is allocated. At the end of this process, an additional slot reply packet is sent informing the additional slot that the sensor node is disconnected. It is also notified that the slot has been canceled by sending another sensor node cancellation packet which has previously used this slot.
## 4.2 Routing Protocols
Routing is one of the major problems of the KAAs and solutions for this prob- lem continue to be developed. Due to problems with wireless sensor networks, it is difficult to develop an efficient routing algorithm. These difficulties hamper the use of existing enhanced routing algorithms in the KAA. For this reason, it is inevitable to develop special routing algorithms for KAAs. In the next section, some routing algorithms developed for KAAs will be explained.
### 4.2.1 SPIN (Sensor Protocol For Information Via Negotiation) 
[8]In this protocol, every point of information is spread out over the network. Thus, results can be obtained immediately from any query to any desired point. SPIN the routing protocol there is a part of the data collected from the points(metadata). [9]The metadata is checked before a data is completely retrieved. Thus, unnecessary data transfer is prevented and energy efficiency is ensured.In the SPIN protocol, three operations are executed between nodes.These;
**1.** When there is new data, the node broadcasts the ADV (advertisement) packet.
**2.** Non-seed nodes send the REQ packet to accept the incoming advertisement package.
**3.** Data is sent to nodes requesting data via DATA package.
### 4.2.2 Directed Diffusion (DD)
The direct propagation protocol is a data-centric protocol. Energetic efficient it is qualitatively named for the data to use. [10] An example is to obtain information about flowering plants from sensor nodes that are used to monitor plants.The SINK sensor broadcasts a continuous request for the desired information from the nodes. Request area the nodes send the requested information to SINK. When the first information is sent to SINK,determines the most convenient way to obtain the actual data. The best performing nodes are selected when determining this path. This process is called reinforcement.In some cases the node used can be changed if the quality is reduced during data query on the node specified by SINK. This process is called negative amplification.
### 4.2.3 LEACH (Low-Energy Adaptive Clustering Hierarchy)
A low-energy adaptive clustering hierarchy is a cluster-based protocol involving distributed cluster formation.[11]Cluster head elements are randomly selected and vary cyclically with energy states. Data processing and aggregation operations are performed by the node selected by the cluster head. Cluster headers select the code to be used in the cluster.[12]CDMA is used for inter-cluster   communication. The cluster head sets the sending times of the nodes in the cluster. TDMA is used in the cluster. Thus, conflicts within the cluster and between communities are reduced.An irregular cluster head with random cluster head scatter distribution in the LEACH protocol may occur. This may cause the data to be obtained without being reliable. In addition, irregular settlement can cause unnecessary communication.
### 4.2.4 PEGASIS (Power-Efficent Gathering in Sensor Information Systems)
[13]In this protocol, nodes are arranged instead of cluster.Nodes can only communicate with the nearest neighbor node, and only a randomly selected node can send information to SINK. Only when there is transmission between nodes that are close to each other, the life time of the network increases. The data passes through several nodes. The main problem encountered with this protocol is delayed.
### 4.2.5 Geographical and Energy Aware Routing (GEAR)
Geographical and Energy-Aware Routing (GEAR) algorithm uses the query-response model. Each node assumes its own position, energy level, neighbors' locations, and energy levels. During the first phase, the query is sent to region R using neighbor selection methods with energy-conscious and geographical knowledge. In the second phase, Recursive Geographic Forwarding or Restricted Flooding is used to propagate the packet to the R region.
# 5.Conclusion
As a result, the sensor variants are described in detail with the media access and communication protocols used in the sensors.
# 6.References
[1] Holger Karl and Andreas Willig, Protocols and Architectures for Wireless Sensor Networks.: John Wiley & Sons Ltd, 2005.

[2] Musa Çibuk, WIMAX/IEEE 802.16 Ağları Üzerinden Web Tabanlı Bio-Telemetri Uygulamaları İçin Protokol Tasarımı Ve Gerçekleştirilmesi. Elazığ, 2009.

[3] Hai Chen, Bingqing Wei, and Dongsheng Ma, "Energy Storage and Management System With Carbon Nanotube Supercapacitor and Multidirectional Power Delivery Capability for Autonomous Wireless Sensor Nodes," IEEE Transactions on Power Electronics, vol. 25, no. 12, pp. 2897-2909, 2010.

[4] Nikolas A. Pantazis and Dimitris D. Vergados, "A survey on power control issues in wireless sensor networks," IEEE Communications Magazine, vol. 9, no. 4, pp. 86-107, 2007.
 
[5] Wei Ye, John Heidemann, and Deborah Estrin, "Medium Access Control with Coordinated Adaptive Sleeping for Wireless Sensor Networks," IEEE/ACM Trans. Net, vol. 12, no. 3, pp. 493–506, 2004.

[6] T. Van Dam and K. Langendoen, "An Adaptive energy-efficient MAC protocol for Wireless Sensor Networks," in In The First ACM Conference on Embedded Networked Sensor Systems, Los Angeles, CA,USA, 2003, pp. 171–180.

[7] Celal Çeken, "An energy efficient and delay sensitive centralized MAC protocol for wireless sensor networks," Computer Standards & Interfaces, no. 30, pp. 20–31, 2008.

[8] Joanna Kulik, Wendi Heinzelman, and Hari Balakrishnan, "Negotiation-Based Protocols for Disseminating Information in Wireless Sensor Networks," in 5th Annual ACM/IEEE International Conference on Mobile Computing and Networking, 2002, pp. 169-180.

[9] Ian F Akyildiz, Weilian Su, Yogesh Sankarasubramaniam, and Erdal Cayirci, "Wireless sensor networks: a survey.," Computer Networks, vol. 38, no. 4, pp. 393-422, March 2002.

[10] Chalermek Intanagonwiwat, Ramesh Govindan, Deborah Estrin, John Heidemann, and Fabio Silva, "Directed diffusion for wireless sensor networks," IEEE/ACM Trans. Networking, vol. 11, no. 1, pp. 2-16, 2003.

[11] W.R. Heinzelman, A. Chandrakasan, and H. Balakrishnan, "Energy-Efficient Communication Protocol for Wireless Microsensor Networks," in System Sciences, 2000. Proceedings of the 33rd Annual Hawaii International Conference, 2000, pp. 1-10.

[12] Ahmed A. Ahmed, Hongchi Shi, and Yi Shang, "A Survey on Network Protocols for Wireless Sensor Networks," in Information Technology: Research and Education, 2003. Proceedings., 2003, pp. 301-305.

[13] Stephanie Lindsey and Cauligi S. Raghavendra, "PEGASIS: Power-efficient gathering in sensor information systems," in IEEE Aerospace Conference Proceedings, vol. 3, 2002, pp. 1125-1130.
