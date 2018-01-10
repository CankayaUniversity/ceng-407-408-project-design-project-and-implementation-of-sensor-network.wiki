ÇANKAYA UNIVERSITY
FACULTY OF ENGINEERING
COMPUTER ENGINEERING DEPARTMENT


### Project Report

Version 1


CENG 407

Innovative System Design and Development I


**Design and Implementation of a Sensor Network**


**Taylan Ersen**
201611668

**Buse Biçer**
201611658

**Haluk Mesut Mercimek**
201011035


Advisor: **Assist.Prof.Dr.Sibel Tarıyan Özyer**


## Table of Contents
	
Abstract

**1. INTRODUCTION**

**2. LITERATURE SEARCH**
	
   2.1. Sensor Types
	
   2.2. Sensor Technologies

**3. SUMMARY**

**4. SOFTWARE REQUIREMENTS SPECIFICATION**

4.1. Introduction  
 
   4.1.1. Purpose
	
   4.1.2. Scope of Project
	
   4.1.3. Glossary
	
   4.1.4. References
	
4.2. Overall Description
	
   4.2.1. Product Perspective
	
   4.2.2. Development Methodology
	
   4.2.3. Operating Environment	

4.3. REQUIREMENT SPECIFICATION	

   4.3.1 Parking sensor requirements

   4.3.1.1 Parking Sensor

   4.3.1.2 System Activation

4.3.1.2.1 Distance Meter

4.3.1.2.2 Control Circuit

4.3.2 Functional Requirements

   4.3.2.1 Parking Management Use Case

4.3.3 Software System Attributes

   4.3.3.1 Reliability

   4.3.3.2 Security

   4.3.3.3 Availability

   4.3.3.4 Portability

   4.3.3.5 Performance 

4.3.4 Safety Requirement

**5. SOFTWARE DESIGN DESCRIPTION**

5.1. Introduction 
 
5.1.1 Problem Definition

5.1.2 Purpose

5.1.3 Scope

5.2. ARCHITECTURE DESIGN

5.1.1 Class Diagram

5.2.2 Activity Diagram

5.3. USE CASE REALIZATIONS

5.3.1 Brief Description of Figure 4

5.3.1.1 GUI Design

5.3.1.2 Environment Design

5.3.1.3 Sound Editing

5.3.1.4 Characteristic Mechanic Design

**6. CONCLUSION**

Acknowledgement

**7. REFERENCES**

## Abstract   
                  
In electronic applications, the system that performs the sensing process is called the sensor. Internet of Thing (IOT) are data networks that are created by objects communicating with each other through certain protocols without human intervention. This paper includes programming, configuration, management and troubleshooting of sensor networks.
# 1.INTRODUCTION
As of the end of 2016, approximately 6.4 billion to 9 billion devices, excluding smartphones, tablets and computers, are estimated to be connected internete. This number is estimated at about 17.6 billion when all devices are included. By 2020, 30 billion devices are expected to be found in the number of devices that have been developed to monitor and control each one.With IoT, many industrial devices are connected to each other. This communication network is developing in direct proportion to the sensor market. It is predicted that about  1 trillion sensors will be deployed each year in the next  10 years and about 45 trillion sensors will be connected to the network in 20 years.Intelligent sensors represented only a small part of the IoT, but without them IoT could not be present either. Intelligent sensors play a crucial role in data distribution, are an important activator for many new applications, and bring more connectivity and analytics to the Internet chain of objects. In addition to sensors, radio frequency identification (RFID) tags and readers are often used in IOT applications.This paper includes programming, configuration, management and troubleshooting of sensor networks. Internet of Thing (IoT) device configuration has been supported by Cisco Packet Tracer 7.0. Smart things will be investigated and used in this project to design and implementation of the sensor networks.
# 2. LITERATURE  SEARCH

## 2.1 Sensor Types

**2.1.1 Ultrasonic sensors:** Designed for contactless sensing of solid and liquid objects. These sensors are used for a variety of functions from monitoring the water level in a tank to detecting fluid proximity to fluid recognition / concentration. Ultrasonic sensors have become an indispensable element for IoT product development and are widely used to create intelligent linked products (such as intelligent trash cans). These sensors are designed to produce high frequency sound waves and receive the reflected echo from the target. These sensors are used in a wide range of applications where it is not important to determine colors, surface texture or transparency.

**2.1.2 Liquid identification sensors:** Includes changes in the speed of sound propagation between different fluids. The sensor measures the ToF (time of flight) value of a known distance. This value can be analyzed by comparing it with the lookup table values used to define the liquid.

**2.1.3 Light sensors:** Can be considered in the proximity sensor category. It is a simple sensor that changes the voltage of the photoresistor or photovoltaic batteries in parallel with the amount of light detected.

**2.1.4 Color sensors:** The different colors are reflected at different intensities. For example, the orange color reflects a larger amount of red light than the green color. They can be used to detect the presence of an object with a particular color, or to detect objects or surfaces.

**2.1.5 Touch sensors:** Can be included in the proximity sensors category and is designed to sense objects in direct contact or at a small distance.

**2.1.6 Infrared sensors:** Infrared sensor and stripe control system measures the IR light transmitted through the IR LED to find objects in the medium. It is commonly used to create intelligent products on the Internet of objects that use sensors such as infrared sensors, proximity sensors, motor control and level sensors. These sensors can find a wide range of industrial applications from military products to consumer goods. Infrared sensors are also used to create a range of intelligent products such as heart rate and fitness monitors, security alarm circuits and smart toys. Such a sensor is very popular in navigation applications such as object avoidance, distance measurement, or line-following applications. It is very sensitive to infrared lights and sunlight. This means that IR sensors can be used with high sensitivity in low light areas.

**2.1.7 Sonar sensors:** Primarily used in navigation applications for object detection. Such a sensor is so expensive that it takes place in projects with large budgets. These sensors with high performance are used in underground or submersible robot applications.

**2.1.8 Laser sensors:** Used to track and detect a long-distance target with laser light. Laser sensors are very sensitive and very expensive at the same time

## 2.2. Sensor Technologies

In the typical architecture of a wireless sensor, five component. These are the power supply, memory unit, sensing unit, processing unit and communication unit. The sensing unit may comprise more than one sensor and an analogue digital converter (ADC). Sensors information such as acceleration, heat, pressure, humidity are the hardware units that measure. Analog information measured by the sensors is converted to digital information by the ADC unit and transmitted to the processing unit. The processing unit consists of a micro controller and an internal memory. A transaction unit is a unit that manages how the node behaves, performs operations, and controls other components. The communication unit allows the wireless sensors to communicate with each other between the center node. The wireless transmission medium may be radio frequency, optical or infrared. In this section, each unit is examined separately.

**2.2.1 Processing Unit:** The process unit wireless sensor will do the work by communicating with other internal units receiving sensor information, storing necessary information in memory, communicating with other nodes, and carrying out related communication protocols.While units such as high performance processors, digital signal processors (DSP) can be used as a processing unit, they are generally not expected to be low energy consumption from wireless networks and very flexible to communicate with other devices and units.[1]Instead, microcontrollers will be a good choice to use on wireless networks due to their memory capacity, flexibility in communication with other devices, sleep mode for energy efficiency, and programmability. Examples of microprocessors and microcontrollers that can be used in wireless networks are given.

• Intel Strong ARM: Especially when used in PDAs and with KA
is used. SA-1100 model 206 MHz with 32 bit RISC architecture
it has a core at speed.

• Texas Instruments MSP 430: Texas Instruments offers all microcontrollers
under the definition of MSP-430. Developed for embedded systems
a micro-controller.

• Atmel ATmega: Atmel AT mega128L, 16-MHz speed with 8-bit RISC architecture
is a micro-controller. Use in embedded systems is suitable for general environmental       
 conditions has an external interface that can be used.

**2.2.2 Communication Unit**

The communication unit is the unit that enables communication between the nodes. For communication optical (laser), infrared (IR), radio frequency (RF) etc. communication environments can be used.The communication unit is also selected according to the transmission environment to be used. Communication can be one-way and two-way. The task of the transceiver unit to receive the information from the unit and communicate it to the related party by using the physical medium to be communicated. In the same way, the signals coming from the transmission environment are demodulated and sent to the processing unit. Some characteristics of the transceiver unit to be selected for the wireless sensor node features. Service ability to top tiers, power consumption and energy efficiency, carrier frequency and multi-channel availability, state change times and energy, data rate, modulation, coding, transmission power control, noise factor, gain, receiver sensitivity, frequency and stability are taken into consideration. Many transceiver units have four operational states.

• Transmit status: The transmitter part of the transceiver is active and the transceiver is transmitting energy.

• Receive status: The receiver status is active.

• Idle status: The receiver-transmitter is ready to receive data but is not actively receiving data. In the event of an idle, many parts of the transceiver are active.

• Sleep status:  A state in which many important units of the transceiver wait indefinitely.

**2.2.3 Detection Unit**

[2]The sensor unit receives the information desired from the outside world and processes the information unit. There are two modules connected to the sensor module. These sensor and analog signals to digital signals. Sensors if necessary to classify. Classification by Measured Sizes: Measured Sizes by Sensors 6 disassembly.

• **Mechanics:** Length, area, mass flow, force, momentum, pressure, speed,
acceleration, position, sound wavelength and intensity

• **Thermal:** Temperature, heat flow

• **Electrical:** Current, voltage, resistance, inductance, capacitance, dielectric coefficient, polarization, electric field strength and frequency

• **Magnetic:** Magnetic field strength, flux density, magnetic moment, magnetic permeability coefficient

• **Radiation:** Density, wavelength, polarization, phase, reflection, transmission

• **Chemical:** Concentration, amount of content, oxidation / reduction, reaction rate, PH value,
Classification according to output sizes: They are divided into analogue and numerically. Digital output sensors, which are alternatives to analog outputs, because they can communicate with each other.
Classification according to Feed Needs: Sensors need two classifiable.

• **Passive Sensors**; Without any external energy from the outside (feed chemical or physical values) size. An example of this type of sensor is termocouple (T / C) or thermal switch can be indicated.
• **Active Sensors**;  An external source of energy is needed for work they require. These sensors are typically used to measure weak signals.

**2.2.4 Memory Unit**

Random access memory is used as internal memory (RAM). From the sensor the information is borne by this memory from information from other nodes and the storage space that the processor needs to perform operations. However, RAM memories lose information on power failure. For this reason, the information that needs to be stored is stored in flash memory-like memories used as external memory. Program codes that determine the work and behavior of the wireless sensor are stored in ROM memory or EEPROM memories.

**Power Source**

Sensors have energy consumption due to sensing, data processing and communication. The energy required in the sensors is stored in the battery. Two types of batteries, rechargeable and non-rechargeable, are used. Today's sensors are being developed to be able to use renewable energy resources as well. The power supplies are limited and the sensors stay alive longer power management policies are used. There are two power management policies commonly used in peripherals;

• **Dynamic Power Management (DPM):**

System components that are not currently in use or inactive during sleep mode or off to save power[3].

• **Dynamic Voltage Scaling (DVS):**

The sensor it works by switching between power levels, depending on the current workload. The operating voltage of the sensor can be changed together with the frequency, it is possible to reduce them. [3]Especially in non-intensive studies, the voltage and frequency are reduced and less power is consumed.

# 3.Summary

As a result, the sensor variants are described in detail with the media access and communication protocols used in the sensors.

# 4.Software Requirements Specification

## 4.1. Introduction

### 4.1.1 Purpose

In recent years there has been rapid growth in cloud computing, social networking technologies and internetworking technologies. Therefore, the need is increasing with each passing day that the Network Engineer all over the world. Network Engineers are responsible for designing, installing, deploying, maintaining and troubleshooting product or test networks, and often must also work with users. Theoretical and practical knowledge of high quality Network Engineers will be preferred in the future. Cisco environment and devices have a significant place in practical networking applications. Also, we have need high quality network engineers in Turkey. Internet of Thing (IoT) device configuration has been supported by Cisco Packet Tracer 7.0. Smart things will be investigated and used in this project to design and implementation of the sensor networks. Sensor programming will be applied by the project team. Students will have the opportunity to work seeing the actual working area of network engineering by using Cisco Packet Tracer Simulation Program with this senior project. Also sensor programming will be used to control the sensor in this project. The project will cover how to program, configure, manage, and troubleshoot Sensor Networks. By the end of this project, students will be able to learn how to configure and program of the sensors. The purpose of this document is to create a sensor simulation between various technological items using Cisco Packet Tracer. Sensors are the most important factor that makes our life easier. Production and productivity is very important for sensor technology, has a vital importance in today's world. The aim of this simulation program is to make more profits from both time and energy using advanced technologies. Our other goal is to prevent people from using old technologies and programs and to be more connected with new technologies. The SRS document explains how participants interact with the simulation. This document explains how sensor applications and their variants work.

### 4.1.2 Scope of Project

Cisco, suspicious traffic patterns, policy violations, and devices in your environment that provides the tools you need to detect danger. Cisco is one of the core programs that make people's processes, data and network connections, Internet security and the Internet. According to Cisco, the information with businesses, individuals and countries, new skills, and more rich in actions which present unexpected experiences, and economic opportunities by converting people, processes, data and things, network connections not previously to bring together to make a much more relevant and valuable. Now people on the internet as well as attributes of physical objects. Physical objects using sensors, can talk with each other , transferring data, and even physical each other to give a command to perform the action. For example, sensors can be created by using positive changes in the lives of students at Cisco. The name of this system IOE at Cisco.IOE means Internet of Everything. The Internet of everything (IOE) people, processes, data and things over the network connection to the Internet of things provides the foundation for education. According to Cisco, IOE information with businesses, individuals and countries, new skills, richer experiences, and economic opportunities which present unexpected action into people, processes, data and things to make network connections more relevant and valuable to you, such as to bring together. The widespread adoption of technology in education, reveal the strength of IOE, and will make education more related to the original course and beyond. The proliferation of mobile devices, educational institutions and student behaviors the activities will allow you to collect data to interpret. Such data, when used wisely individual needs, learning styles and requirements in accordance with the will ensure that can provide personalized education. The IOE has the potential to integrate education technology in many ways.IOE has 4 parts.People , processes , data and things. For example, students can tag their work as a part of physical objects, collect data about these objects and this information can enhance the accuracy of their research by sending them to other programs for analysis. Research students can also access their data, or watch a programme about climate change denizbili you can observe the animals in their natural habitat through live Internet cameras or sensors may collect data about the movements of animals through their body and mounted. Students can use sensors, The distance they walk or run, pulse, and other can use to monitor metabolic functions by collecting data about their daily activities. Things can be physically connected to both the internet and people via sensors objects. Sensors become the sound of things: Sensors gather data things can perceive what is happening around them and make better decisions it makes it possible for people to present more direct information to people and machines. In the field of training, objects are equipped with IP-specific sensors, location data can be monitored and a continuous stream of information can be provided to archeology or history students. Sensors also play a vital role in student safety. California Security cameras integrated into school networks to monitor buildings in Oakland, and students, teachers and parents in educational settings thanks to motion sensors all the elements that could create a danger to the environment are being removed. Special education is another area where sensors can be a tremendous influence. Thanks to the sensor gloves invented in Australia, feedback can be given to children learning Australian sign language from the computer. The student wearing the glove shows a sign; this information is transferred to the computer and the student gives feedback as to whether the sign of the computer learner is correct or not. Headings help students with attention deficit and hyperactivity disorder and / or easily distracted students. Heads equipped with sensors monitor brain activity and the student, who has found an increase in concentration, presents a prize. The link between real objects (things) and information about the web base about them is a very important step for education. If we give another example of sensors , for Oakland, California citizens, the safety and security of their youth is a top priority. In 2005, violence in the city affected the student's continuity. Students in the Oakland Unified School District felt that their school lacked a safe learning environment, so their ties with the school weakened and they were absent from their classes. With the surprise of Cisco surveillance technology, private cameras and sensors installed in schools have allowed managers, security officers and operations chiefs to remotely reassemble school security cameras to respond quickly and accurately to emergencies. By connecting these devices to school networks, school administrators have been able to perfectly cover all entrance, exit, common area, parking area, bus stops and sports facilities, making students feel more secure and reducing attendance.
### 4.1.3 Glossary

**Material & Definition**

•	**Arduino Uno R3:** It is the Arduino type that uses an ATmega328 processor. There are 14 digital input / output pins.

•	**Breadboard:** Before electronic circuits are designed, they are used to check whether the circuit elements are working or whether the connections are incorrect.

•	**Ultrasonic Distance Sensor:** Distance measurements can be made without touching the object with sensors using ultrasonic sound waves.

•	**Buzzer:** It is a device that provides different sound signals.

•	**Colorful Leds ( Light Emitting Diode):** When the current passes through, the photon emits light by removing the light.

•	**220ohm Resistances:** Resistance in electrical circuits is a challenge for the electrical current passing through a conductor.

•	**Jumper Cables:** The cables that provide the connection between the breadboard and the arduino.


### 4.1.4 References

W.R. Heinzelman, A. Chandrakasan, and H. Balakrishnan, "Energy-Efficient Communication Protocol for Wireless Microsensor Networks," in System Sciences, 2000. Proceedings of the 33rd Annual Hawaii International Conference, 2000, pp. 1-10.
Ahmed A. Ahmed, Hongchi Shi, and Yi Shang, "A Survey on Network Protocols for Wireless Sensor Networks," in Information Technology: Research and Education, 2003. Proceedings., 2003, pp. 301-305.
Stephanie Lindsey and Cauligi S. Raghavendra, "PEGASIS: Power-efficient gathering in sensor information systems," in IEEE Aerospace Conference Proceedings, vol. 3, 2002, pp. 1125-1130.
Dragos Petcu; Bogdan Iancu; Adrian Peculea; Vasile Dadarlat; Emil Cebuc, "Integrating Cisco Packet Tracer with Moodle platform: Support for teaching and automatic evaluation" in RoEduNet International Conference 12th Edition: Networking in Education and Research, 2013, pp. 1-6.

## 4.2. Overall Description

### 4.2.1. Product Perspective

Cisco and all its equipment is a sophisticated simulation program designed to make people's lives easier, safer, and more reliable. With it’s built in simulation equipment, Cisco makes it easy to create experimental cases.

### 4.2.2. Development Methodology

We experimentally used the student education system to improve the project. Our main method is to make positive changes in human life by using sensor technologies. These systems are very simple and impressive systems that can be used in short walks and long walks. Sensor systems have a lot of advantages. They can be used easily on the field, they are simple to install and use, they are very cheap, they can collect data very fast in a short time, they are open to development and acceleration, they can work under any conditions.

### 4.2.3. Operating Environment

This project will run on Arduino, programming implementation with Arduino IDE and design via fritzing.

![](https://i.hizliresim.com/nJ4gmg.jpg)

Figure 1: Project Drawing With Fritzing

## 4.3.REQUIREMENT SPECIFICATION

### 4.3.1 Parking sensor requirements

**4.3.1.1 Parking Sensor**

One of the biggest troubles of those who start to drive today is to park the vehicle correctly. Parking sensor that have become Standard for many new vehicles are not available in older models. However, in terms of installation and cost, parking sensors can be easily installed on vehicles. With the parking sensor, you can park your vehicle comfortably without fear of crashing. These sensors are often found on the rear and front sides of some vehicles, even though they are on the rear of the vehicle. There are sensors installed in the front and rear bumpers of the vehicle. These sensors are parking sensors that operate with sound waves. Park sensors are devices that can produce both sound waves and receive sound waves that they produce.

**4.3.1.2 System Activation**

**4.3.1.2.1 Distance meter**

The system will measure the distance. b. When the distance falls below a certain value, the sensor sound speed will start to increase. c. This will come to the fore with an audible proclamation of ‘dıt dıt’. d. The frequency of this periodic warning signal will increase as the distance decreases. e. The obstacle gives an audible signal closer than a certain distance. The frequency of the audible warning increases as the obstacle approaches the system. So the sensor about the distance of the object gives us information.

**4.3.1.2.2 Control Circuit**

An arduous development card will be used for this circuit. b. The genertion of the trigger signal and the capture of the echo signal will be carded. 3.1.2.3 Output Units a An LCD shows us the distance information may be an LED array for seven segement display or relative distance. b. The audible warning systems can also be considered as an output unit.

**4.3.2 Functional Requirements**

**4.3.2.1 Parking Management Use Case**

Use case:

•	Start parking

•	Give a warning

•	Parking is over and the system is disabled

Figure 2: Parking Management Use Case 
![](https://i.hizliresim.com/4GN810.png)

**Brief Description:** 
In Parking Management diagram(Figure 2) explains the basic operations which is related to entering system of driver and sensor system. 

**Initial Step by Step Description:**

1.The driver will start to park the car and switch on the system. It is ensured that we do not park in this way easily. The rate of damage to the vehicle is reduced by switching on the system. The possibility of harming other people decreases with the system.

2.In order to park the car comfortably and conveniently, the system warns of ‘’ dıt dıt ‘’. With this warning, it will be easier to park the car for beginners. This system also saves fuel, time and labor, as well as to eliminate the risk of vehicle crashing. 3.The driver conveniently parks the driver’s car, using time well, saving fuel and avoiding accidents, and the system is disabled.

Use case:

•	Active system

•	control system

•	initiate system

•	increase warning

•	disable system

Figure 3: Active Park System Use Case
![](https://i.hizliresim.com/jQdjXG.png)

**Brief Description: **Figure 3 is a active park system use case diagram. In this use case diagram, when the driver begins to park the car, the system switches on and starts warning the first obstacle, after the driver has finished parking the car, the system is disabled.

### 4.3.3 Software System Attributes

**4.3.3.1 Reliability**

•	Disabled by the driver is noticed and gives warning.

•	It reduces the probability of an accident by 80 percent.

**4.3.3.2 Security**

•	It allows you to park easily and prevents you from hurting people to another car.

•	Protect the car from damage.

**4.3.3.3 Availability**

The new model is compatible with the old model cars.

•	The sensor has a warning sound.

•	The sensor increases the warning sound when the drive approaches obstruction.

•	The parking sensor has an easily understandable color display.

**4.3.3.4 Portability**

•	Even when we change the car, the new one can be inserted into the car.

•	It’s small and it’s compatible with every car.

**4.3.3.5 Performance**

•	The driver should not give a warning before the driver starts parking the car.

•	The warning of the system should increase as the obstacle approaches.

•	The sensör driver should not have time to park the car.

**4.3.4 Safety Requirement**

The intention of the parking sensor is to asist the driver in making a distance report when parking your vehicle. Never forget that control is on the drive. Damage, accidents and injuries caused by improper installation or use of the parking sensor are entirely the responsibility of the user.

# 5.Software Design Description

## 5.1 Introduction

**5.1.1 Problem Definition**

Today, traffic problems have begun to arise due to the increase in the number of vehicles, transportation infrastructure problems, and the increase of car drivers. It is coomon stres of those who drive for the first time and those who have been streering for many years; parking problem. Especially if you have to go back and park your car, this stres increases more. To alleviate these problems, we  have developed a parking sensor for easy parking, preventing accidental parking, comfortable driving, and preventing small accidents when parking. Thus, our drivers will park their vehicles more regularly and eaisliy, and comfort will be provided for both the pedestrian and other vehicles. 

**5.1.2  Purpose**

Purpose of this software design documents(SDD) is to give reader information about design specifications of our software. With today’s increasing number of vehicles, drivers are having difficulty finding parking spaces. The driver is stressed when he starts to park the car at the yard looking for a lot parking. Parking the car is a problem for most drivers when it is lost. The overall system is a system that faciliates vehicle owners. Park sensors, which have become Standard for many models of the new model, are easily fitted to vehicles in terms of installation and cost for  the odd model vehicle. The parking sensor is useful in terms of environmental protection, easy parking, fuel economy. The electromagnetic waves that the parking sensor is transmitting are used to audibly and visually indicate live and inanimate obstacles that are outside the drivers’s field of view. With the parking sensor, you can park your  vehicle comfortably without fear of crashing. The parking sensor system work in all environments. It is an indispensable hepler when the night is rainy, snowy, foggy and you are restricted. But in some exceptional cases the sensor may not work. For example: reasons such as sludge remaining on the sensor can be misleading. The parking sensor allows you to measure the distance between the obstacle behind the car with the help of ultrasonic detectors placed in the rear bumpers of the cars. When the parking sensors are about a meter away, they are switched on and intermittently alert you with signal sounds. As the distance between the object to be contacted decreases, the range of signal sounds decreases. At the point where you need to stop, the sound constantly warns you in a continuous manner. When we hear the wearning sound constantly, there will be a distance of about 25-30cm between the caller and the object. Of course, the park sensor will be an effective factor in solving the parking problem, but it is not right to move carelessly just by trusting the sensor. The sensor allows you to park your car easily even in a dark car park. With this device you will be able to park safely.
For this reason, you should consider using sensors, because this system will provide extra safetly conditions. The design was developed to preverse the original shape of the vehicles. Through the sensor, car accidents will be avoided. At the same time, the parking sensor allows you to save on time, cost and energy.

**5.1.3 Scope**

This document contains features related to the perking sensor. They explain in detail how the parking sensor works. The are 2 types of sensor: ultrasonic and electromagnetic.
The ultrasonic word means higher sound. These ultrasonic sound waves have a frequency band of 20 kHz-500kHz that the human ear can not hear. Distance measurements can be made any contact with the object using ultrasonic sound waves. The measurement range of high frequency sensors is smaller than at low frequencies. The cause of this difference is the weakening of the signal that we can match with the friction force in motion problems. Disturbing effectes in the environment when moving in the sound environment cause the sound to weaken at the speed. The appropriate sensing range must be considered when selecting the sensor. For this, sensing distance, spacing and surface type should be considered. In addition, the hardness and softness of the target floor must be taken into consideration when selecting the sensor. In order for the sensor to work properly, the electrical noise must be removed as much as possible. Therefore, the choice of quality power source is critial for clean operation. When voltage is a applied to piezoelectric ceramics, a mechanical oscillation occurs according to the magnitude and frequency of applied voltage. On the other hand, when a mechanical vibration is applied to the piezoelectric ceramics, a voltage is generated. Based on these two principles ultrasonic sensorsa re made. Ultrasonic sensors have both receiver and transmitter. The receiver section that transmits the ultrasonic wave and the receiver section that detects the reflected ultrasonic wave have thin piezoelectric ceramics. In ultrasonic sensors, this receiver and transmitter section may be separete or combined. In order to minimize the error rate of the sensor in the measurements, the installation location must be selected correctly. There should be as few obstacles as possible between the sensor and the target surface. In addition, the angle between the sensor and the target surface must be 90 degrees. If the sensor is to be used in the open area, the installation site should not receive sunlight. Because of the incoming rays, the sensor gets warm and damaged. We use ultrasonic sensors frequently in our daily lives. Vehicle parking sensors are also widely used in daily life for ultrasonic sensors. Some parking sensor can detect moving objects as well, whatever the sensor reacts to. In the case of an ultrasonic system, when a sensor receives a detected signal or wave, all the sensors behind the vehicle send a signal or wave at the same time. Depending on whether the sensor receives the transducing wave, it also detects moving objects and alarms the sensor.
Parking sensors use a type of sonar. The term sonar is an acronym for sound navigation and radar; it's used for calculating the distance and/or direction of an object from the time it takes for a sound wave to travel to the target and back. An ultrasonic sensor is a speaker or microphone that emits or receives ultrasound. There is also a type that can handle both emission and reception. Vehicle parking sensors are equipped with this type of sensor.

## 5.2 Architecture Design

**5.2.1 Class Diagram**

![](https://i.hizliresim.com/vJ0n3p.png)

Figure 2: Class Diagram of Design and Implementation of Sensor Network
Figure 2 displays information about connections between the systems within the simulation. Project Class is the main system, which contains other systems. It is responsible for connections between other systems such as breadbord,sensor and led.In the Led class has include wled(whiteLed), yled(yellowLed) and bled(blueLed). Breadbord class has contains the elements found on own. sensor class represent technical term about the project.

**5.2.2 Activity Diagram**

![](https://i.hizliresim.com/YO1rmD.png)

Figure 3: Activity Diagram of Project

## 5.3 USE CASE REALIZATIONS

![](https://i.hizliresim.com/3pXY0O.png)

Figure 4: Simulacrum Project

**5.3.1 Brief Description of Figure 4**

Components of the Simulacrum Project are shown in the Figure 6. All designed systems are shown in the schematic above. These components work in interaction with each other and thanks to the sensors in the center.

**5.3.1.1 GUI Design**

Device Sensor: The device sensor is used to collect raw endpoint data from network devices. The final point information is collected from the ability to create profiles of devices. Profiling is the determination of the type of endpoint that is based on information collected from various Protocol packets from an endpoint during a connection to a network. The system's capacity to create profiles consists of 2 parts. Collector , collects endpoint data from network devices. The task of the analyzer is to specify the data processing and the type. The device sensor symbolizes the embedded collector process. As shown in the picture above, the profile system of the Cisco sensor and the path that the sensor follows in the context of other users are shown. A sensor capable device collects end device information from network devices using the Cisco Discovery Protocol, LLC and DHCP protocols, which are statically configured filters, and opens that information in the context of a registered customer's access session. The access session represents the connection of the end device to the network device. The device sensor has internal and external clients. Internal clients include 4 different components. The component device classifier, the Atm switch processor, the msi proxy, and the energy wise. Another name of the external client is the identity services engine (ISE). The ISE uses some radius operations to calculate endpoint data and performs calculations. Accounting messages containing profile data are generated with profile events and Other session-related data, such as session events and MAC address and input port, and sent to internal and external users. Device sensor port security protects the switch against memory exhaustion and deadlock during sudden or unintentional denial of service attacks (DoS) attacks. The sensor limits the maximum device monitoring session to limit 32.

**5.3.1.2 Environment Design**

This device, which is very small in environmental design, can be easily installed into all systems. The purpose of this system is to provide the user with the correct information in the easiest and fastest way by getting correct information from the system. The basic components of the system are the inputs and outputs that are received and transmitted. The system moves in this direction.One is to operate the system properly in accordance with the user's request.

**5.3.1.3 Sound Editing**

The system has a small sound design module. The system is normally a silent system, but if there is a fault in the calculations or in the absorber, this sound will warn the user with a high sound.

**5.3.1.4 Characteristic Mechanic Design**

This software and design module enables to use the best quality, reliable and up-to-date electronic systems by using various system sensors. The software is important in today's technology. CISCO makes our life easier thanks to the quality sensors developed.

# 6.Conclusion

In conclusion,this project will reduce the risk of accidents and help drivers. After when literature review is completed, we have done Software Requirements Specification (SRS) and Software Design Document (SDD). In during of the progress, we completed the tasks step by step.

### Acknowledgement 

We are grateful for guidance we have received from Assist.Prof.Dr.Sibel Tarıyan Özyer. The help we received from them was a great asset to improve this project and ourselves.

# 7.References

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





 
