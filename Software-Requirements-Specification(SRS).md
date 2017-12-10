# Software Requirements Specification
### Design and Implementation of a Sensor Network
**Haluk Mesut MERCİMEK, Buse BİÇER and Taylan ERSEN**

**11/12/2017**


# Table of Contents

## List of Figures

**1.INTRODUCTION**

**1.1.**	Purpose

**1.2.**	Scope of Project

**1.3.**	Glossary

**1.4.**	References

**2.OVERALL DESCRIPTION**

**2.1.**	Product Perspective

**2.2.**	Development Methodology

**2.3.**        Operating Environment

**3.	REQUIREMENTS SPECIFICATION**

**3.1.**	Parking Sensor Requirements

**3.1.1.**	Parking Sensor

**3.1.2.**	System Activation

**3.1.2.1** Distance meter

**3.1.2.2** Control Circuit

**3.1.2.3** Output Units

**3.2**     Functional Requirements

**3.2.1**   Parking Management Use Case 

**3.3**     Software System Attributes

**3.3.1**   Reliability 

**3.3.2**   Security

**3.3.3**   Availability

**3.3.4**   Portability

**3.3.5**   Performance

**3.4**     Safety Requirement

**List of Figures**

Figure 1: Project Drawing With Fritzing

Figure 2: Parking Management Use Case

Figure 3: Active Park System Use Case 


# 1.	INTRODUCTION

## 1.1.	Purpose

In recent years there has been rapid growth in cloud computing, social networking technologies and internetworking technologies. Therefore, the need is increasing with each passing day that the Network Engineer all over the world. Network Engineers are responsible for designing, installing, deploying, maintaining and troubleshooting product or test networks, and often must also work with users. Theoretical and practical knowledge of high quality Network Engineers will be preferred in the future. Cisco environment and devices have a significant place in practical networking applications. Also, we have need high quality network engineers in Turkey.
Internet of Thing (IoT) device configuration has been supported by Cisco Packet Tracer 7.0. Smart things will be investigated and used in this project to design and implementation of the sensor networks. Sensor programming will be applied by the project team.
Students will have the opportunity to work seeing the actual working area of network engineering by using Cisco Packet Tracer Simulation Program with this senior project. Also sensor programming will be used to control the sensor in this project.
The project will cover how to program, configure, manage, and troubleshoot Sensor Networks. By the end of this project, students will be able to learn how to configure and program of the sensors.
The purpose of this document is to create a sensor simulation between various technological items using Cisco Packet Tracer. Sensors are the most important factor that makes our life easier. Production and productivity is very important for sensor technology, has a vital importance in today's world. The aim of this simulation program is to make more profits from both time and energy using advanced technologies. Our other goal is to prevent people from using old technologies and programs and to be more connected with new technologies. The SRS document explains how participants interact with the simulation. This document explains how sensor applications and their variants work.

## 1.2. Scope of Project


      
      
Cisco, suspicious traffic patterns, policy violations, and devices in your environment that provides the tools you need to detect danger. Cisco is one of the core programs that make people's processes, data and network connections, Internet security and the Internet. According to Cisco, the information with businesses, individuals and countries, new skills, and more rich in actions which present unexpected experiences, and economic opportunities by converting people, processes, data and things, network connections not previously to bring together to make a much more relevant and valuable. Now people on the internet as well as attributes of physical objects. Physical objects using sensors, can talk with each other , transferring data, and even physical each other to give a command to perform the action. For example, sensors can be created by using positive changes in the lives of students at Cisco. The name of this system IOE at Cisco.IOE means Internet of Everything. The Internet of everything (IOE) people, processes, data and things over the network connection to the Internet of things provides the foundation for education. According to Cisco, IOE information with businesses, individuals and countries, new skills, richer experiences, and economic opportunities which present unexpected action into people, processes, data and things to make network connections more relevant and valuable to you, such as to bring together. The widespread adoption of technology in education, reveal the strength of IOE, and will make education more related to the original course and beyond. The proliferation of mobile devices, educational institutions and student behaviors the activities will allow you to collect data to interpret. Such data, when used wisely individual needs, learning styles and requirements in accordance with the will ensure that can provide personalized education. The IOE has the potential to integrate education technology in many ways.IOE has 4 parts.People , processes , data and things.
       For example, students can tag their work as a part of physical objects, collect data about these objects and this information can enhance the accuracy of their research by sending them to other programs for analysis. Research students can also access their data, or watch a programme about climate change denizbili you can observe the animals in their natural habitat through live Internet cameras or sensors may collect data about the movements of animals through their body and mounted. Students can use sensors, The distance they walk or run, pulse, and other can use to monitor metabolic functions by collecting data about their daily activities. Things can be physically connected to both the internet and people via sensors objects. Sensors become the sound of things: Sensors gather data things can perceive what is happening around them and make better decisions it makes it possible for people to present more direct information to people and machines.
      In the field of training, objects are equipped with IP-specific sensors, location data can be monitored and a continuous stream of information can be provided to archeology or history students. Sensors also play a vital role in student safety. California Security cameras integrated into school networks to monitor buildings in Oakland, and students, teachers and parents in educational settings thanks to motion sensors all the elements that could create a danger to the environment are being removed.
       Special education is another area where sensors can be a tremendous influence. Thanks to the sensor gloves invented in Australia, feedback can be given to children learning Australian sign language from the computer. The student wearing the glove shows a sign; this information is transferred to the computer and the student gives feedback as to whether the sign of the computer learner is correct or not.
       Headings help students with attention deficit and hyperactivity disorder and / or easily distracted students. Heads equipped with sensors monitor brain activity and the student, who has found an increase in concentration, presents a prize. The link between real objects (things) and information about the web base about them is a very important step for education.
       If we give another example of sensors , for Oakland, California citizens, the safety and security of their youth is a top priority. In 2005, violence in the city affected the student's continuity. Students in the Oakland Unified School District felt that their school lacked a safe learning environment, so their ties with the school weakened and they were absent from their classes. With the surprise of Cisco surveillance technology, private cameras and sensors installed in schools have allowed managers, security officers and operations chiefs to remotely reassemble school security cameras to respond quickly and accurately to emergencies. By connecting these devices to school networks, school administrators have been able to perfectly cover all entrance, exit, common area, parking area, bus stops and sports facilities, making students feel more secure and reducing attendance.




    


## 1.3.	Glossary

 ### Material & Definition
* Arduino Uno R3: It is the Arduino type that uses an ATmega328 processor. There are 14 digital input / output pins.                                 
 	
* Breadboard: Before electronic circuits are designed, they are used to check whether the circuit elements are working or whether the connections are incorrect.

* Ultrasonic Distance Sensor: Distance measurements can be made without touching the object with sensors using ultrasonic sound waves.

* Buzzer: It  is a device that provides different sound signals.
 	
* Colorful Leds ( Light Emitting Diode): When the current passes through, the photon emits light by removing the light.

* 220ohm Resistances: Resistance in electrical circuits is a challenge for the electrical current passing through a conductor.
	
* Jumper Cables: The cables that provide the connection between the breadboard and the arduino.

## 1.4. References

W.R. Heinzelman, A. Chandrakasan, and H. Balakrishnan, "Energy-Efficient Communication Protocol for Wireless Microsensor Networks," in System Sciences, 2000. Proceedings of the 33rd Annual Hawaii International Conference, 2000, pp. 1-10.

Ahmed A. Ahmed, Hongchi Shi, and Yi Shang, "A Survey on Network Protocols for Wireless Sensor Networks," in Information Technology: Research and Education, 2003. Proceedings., 2003, pp. 301-305.

Stephanie Lindsey and Cauligi S. Raghavendra, "PEGASIS: Power-efficient gathering in sensor information systems," in IEEE Aerospace Conference Proceedings, vol. 3, 2002, pp. 1125-1130.

Dragos Petcu; Bogdan Iancu; Adrian Peculea; Vasile Dadarlat; Emil Cebuc, "Integrating Cisco Packet Tracer with Moodle platform: Support for teaching and automatic evaluation" in RoEduNet International Conference 12th Edition: Networking in Education and Research,  2013,  pp. 1-6.

# 2. Overall Description

## 2.1. Product Perspective
Cisco and all its equipment is a sophisticated simulation program designed to make people's lives easier, safer, and more reliable. With it’s built in simulation equipment, Cisco makes it easy to create experimental cases.

## 2.2. Development Methodology
We experimentally used the student education system to improve the project. Our main method is to make positive changes in human life by using sensor technologies. These systems are very simple and impressive systems that can be used in short walks and long walks. Sensor systems have a lot of advantages. They can be used easily on the field, they are simple to install and use, they are very cheap, they can collect data very fast in a short time, they are open to development and acceleration, they can work under any conditions.

## 2.3. Operating Environment

This project will run on Arduino, programming implementation with Arduino IDE and design via fritzing.


![](https://i.hizliresim.com/nJ4gmg.jpg)

Figure 1: Project Drawing With Fritzing

# 3.REQUIREMENT SPECIFICATION
## 3.1 Parking sensor requirements
## 3.1.1 Parking Sensor

One of the biggest troubles of those who start to drive today is to park the vehicle correctly. Parking sensor that have become Standard for many new vehicles are not available in older models. However, in terms of installation and cost, parking sensors can be easily installed on vehicles. With the parking sensor, you can park your vehicle comfortably without fear of crashing. These sensors are often found on the rear and front sides of some vehicles, even though they are on the rear of the vehicle. There are sensors installed in the front and rear bumpers of the vehicle. These sensors are parking sensors that operate with sound waves. Park sensors  are devices that can produce both sound waves and receive sound waves that they produce.
## 3.1.2 System Activation
### 3.1.2.1 Distance meter
a. The system will measure the distance.
b. When the distance falls below a certain value, the sensor sound speed will start to increase. 
c. This will come to the fore with an audible proclamation of ‘dıt dıt’. 
d. The frequency of this periodic warning signal will increase as the distance decreases.
e. The obstacle gives an audible signal closer than a certain distance. The frequency of the audible warning increases as the obstacle approaches the system. So the sensor about the distance of the object gives us information.
### 3.1.2.2 Control Circuit
a. An arduous development card will be used for  this circuit.
b. The  genertion of the trigger signal and the capture of the echo signal will be carded.
3.1.2.3 Output Units
a. An LCD shows us the distance information may be an LED array for seven segement display or relative distance.
b. The audible warning systems can also be considered as an output unit.



# 3.2  Functional Requirements
## 3.2.1 Parking Management Use Case 

Use case:
* Start parking
* Give a warning
* Parking is over  and the system is disabled

Figure 2: Parking Management Use Case
![](https://i.hizliresim.com/4GN810.png)

**Brief Description:**
In Parking Management diagram(Figure 1) explains the basic operations which is related to entering system of driver and sensor system.
Initial Step by Step Description:
1. The driver will start to park the car and switch on the system.  It is ensured that we do not park in this way easily.  The rate of damage to the vehicle is reduced by switching on the system.  The possibility of harming other people decreases with the system.
2. In order to park the car comfortably and conveniently, the system warns of  ‘’ dıt dıt ‘’.  With this warning, it will be easier to park the car for beginners.  This system also saves fuel, time and labor, as well as to eliminate the risk of vehicle crashing.
3.The driver conveniently parks the driver’s car, using time well, saving fuel and avoiding accidents, and the system is disabled.

Use case:
* Active system
* control system
* initiate system
* increase warning 
* disable system

Figure 3: Active Park System Use Case
![](https://i.hizliresim.com/vJ3Rj6.png)

**Brief Description:**
Figure 2 is a active park system use case diagram. In this use case diagram, when the driver begins to park the car, the system switches on and starts warning the first obstacle, after the driver has finished parking the car, the system is disabled.
# 3.3 Software System Attributes
## 3.3.1 Reliability 
*  Disabled by the driver is noticed and gives warning.
* It reduces the probability of an accident by 80 percent.
## 3.3.2 Security
* It allows you to park easily and prevents you from hurting people to another car.
* Protect the car from damage.
## 3.3.3 Availability
*The new model is compatible with the old model cars.
* The sensor has a warning sound.
* The sensor increases the warning sound when the drive approaches obstruction.
* The parking sensor has an easily understandable color display.
## 3.3.4 Portability
* Even when we change the car, the new one can be inserted into the car.
* It’s small and it’s compatible with every car.
## 3.3.5 Performance
* The driver should not give a warning before the driver starts parking the car.
* The warning of the system should increase as the obstacle approaches.
* The sensör driver should not have time to park the car.
# 3.4 Safety Requirement
The intention of the parking sensor is to asist the driver in making a distance report when parking your vehicle. Never forget that control is on the drive. Damage, accidents and injuries caused by improper installation or use of the parking sensor are entirely the responsibility of the user.

