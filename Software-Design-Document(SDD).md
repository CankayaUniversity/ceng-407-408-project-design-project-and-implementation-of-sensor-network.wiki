# Software Design Document
## Design and Implementation of a Sensor Network
### Haluk Mesut MERCİMEK, Buse BİÇER and Taylan ERSEN

**01/01/2018**


# Table of Contents
## 1. INTRODUCTION

### 1.1 Problem Definition

### 1.2  Purpose

### 1.3 Scope

## 2. ARCHITECTURE DESIGN

### 2.1 Simulation Design Approach

**2.1.1 Class Diagram**

### 2.2 Activity Diagram

## 3. USE CASE REALIZATIONS

### 3.1 Brief Description of Figure 4

**3.1.1 GUI Design**

**3.1.2 Environment Design**

**3.1.3 Sound Editing**

**3.1.4 Characteristic Mechanic Design**

**List of Figures**

**Figure 1:** Project Drawing With Fritzing

**Figure 2:** Class Diagram of Design and Implementation of Sensor Network

**Figure 3:** Activity Diagram of Project

**Figure 4:** Simulacrum Project

# 1.Introduction
### 1.1 Problem Definition
Today, traffic problems have begun to arise due to the increase in the number of vehicles, transportation infrastructure problems, and the increase of car drivers. It is coomon stres of those who drive for the first time and those who have been streering for many years; parking problem. Especially if you have to go back and park your car, this stres increases more. To alleviate these problems, we  have developed a parking sensor for easy parking, preventing accidental parking, comfortable driving, and preventing small accidents when parking. Thus, our drivers will park their vehicles more regularly and eaisliy, and comfort will be provided for both the pedestrian and other vehicles. 
### 1.2  Purpose
Purpose of this software design documents(SDD) is to give reader information about design specifications of our software. With today’s increasing number of vehicles, drivers are having difficulty finding parking spaces. The driver is stressed when he starts to park the car at the yard looking for a lot parking. Parking the car is a problem for most drivers when it is lost. The overall system is a system that faciliates vehicle owners. Park sensors, which have become Standard for many models of the new model, are easily fitted to vehicles in terms of installation and cost for  the odd model vehicle. The parking sensor is useful in terms of environmental protection, easy parking, fuel economy. The electromagnetic waves that the parking sensor is transmitting are used to audibly and visually indicate live and inanimate obstacles that are outside the drivers’s field of view. With the parking sensor, you can park your  vehicle comfortably without fear of crashing. The parking sensor system work in all environments. It is an indispensable hepler when the night is rainy, snowy, foggy and you are restricted. But in some exceptional cases the sensor may not work. For example: reasons such as sludge remaining on the sensor can be misleading. The parking sensor allows you to measure the distance between the obstacle behind the car with the help of ultrasonic detectors placed in the rear bumpers of the cars. When the parking sensors are about a meter away, they are switched on and intermittently alert you with signal sounds. As the distance between the object to be contacted decreases, the range of signal sounds decreases. At the point where you need to stop, the sound constantly warns you in a continuous manner. When we hear the wearning sound constantly, there will be a distance of about 25-30cm between the caller and the object. Of course, the park sensor will be an effective factor in solving the parking problem, but it is not right to move carelessly just by trusting the sensor. The sensor allows you to park your car easily even in a dark car park. With this device you will be able to park safely.
For this reason, you should consider using sensors, because this system will provide extra safetly conditions. The design was developed to preverse the original shape of the vehicles. Through the sensor, car accidents will be avoided. At the same time, the parking sensor allows you to save on time, cost and energy.
### 1.3 Scope
This document contains features related to the perking sensor. They explain in detail how the parking sensor works. The are 2 types of sensor: ultrasonic and electromagnetic.
The ultrasonic word means higher sound. These ultrasonic sound waves have a frequency band of 20 kHz-500kHz that the human ear can not hear. Distance measurements can be made any contact with the object using ultrasonic sound waves. The measurement range of high frequency sensors is smaller than at low frequencies. The cause of this difference is the weakening of the signal that we can match with the friction force in motion problems. Disturbing effectes in the environment when moving in the sound environment cause the sound to weaken at the speed. The appropriate sensing range must be considered when selecting the sensor. For this, sensing distance, spacing and surface type should be considered. In addition, the hardness and softness of the target floor must be taken into consideration when selecting the sensor. In order for the sensor to work properly, the electrical noise must be removed as much as possible. Therefore, the choice of quality power source is critial for clean operation. When voltage is a applied to piezoelectric ceramics, a mechanical oscillation occurs according to the magnitude and frequency of applied voltage. On the other hand, when a mechanical vibration is applied to the piezoelectric ceramics, a voltage is generated. Based on these two principles ultrasonic sensorsa re made. Ultrasonic sensors have both receiver and transmitter. The receiver section that transmits the ultrasonic wave and the receiver section that detects the reflected ultrasonic wave have thin piezoelectric ceramics. In ultrasonic sensors, this receiver and transmitter section may be separete or combined. In order to minimize the error rate of the sensor in the measurements, the installation location must be selected correctly. There should be as few obstacles as possible between the sensor and the target surface. In addition, the angle between the sensor and the target surface must be 90 degrees. If the sensor is to be used in the open area, the installation site should not receive sunlight. Because of the incoming rays, the sensor gets warm and damaged. We use ultrasonic sensors frequently in our daily lives. Vehicle parking sensors are also widely used in daily life for ultrasonic sensors. Some parking sensor can detect moving objects as well, whatever the sensor reacts to. In the case of an ultrasonic system, when a sensor receives a detected signal or wave, all the sensors behind the vehicle send a signal or wave at the same time. Depending on whether the sensor receives the transducing wave, it also detects moving objects and alarms the sensor.
Parking sensors use a type of sonar. The term sonar is an acronym for sound navigation and radar; it's used for calculating the distance and/or direction of an object from the time it takes for a sound wave to travel to the target and back. An ultrasonic sensor is a speaker or microphone that emits or receives ultrasound. There is also a type that can handle both emission and reception. Vehicle parking sensors are equipped with this type of sensor.[1]



# 2. ARCHITECTURE DESIGN

## 2.1 Simulation Design Approach

Our project will run on Arduino, programming implementation with Arduino IDE and design via fritzing.

![](https://i.hizliresim.com/nJ4gmg.jpg)

Figure 1: Project Drawing With Fritzing

### 2.1.1 Class Diagram

![class diagram](https://i.hizliresim.com/vJ0n3p.png)

Figure 2: Class Diagram of Design and Implementation of Sensor Network

Figure 2 displays information about connections between the systems within the simulation. Project Class is the main system, which contains other systems. It is responsible for connections between other systems such as breadbord,sensor and led.In the Led class has include wled(whiteLed), yled(yellowLed) and bled(blueLed). Breadbord class has contains the elements found on own. sensor class represent technical term about the project.

## 2.2 Activity Diagram
![Activity Diagram](https://i.hizliresim.com/YO1rmD.png)

Figure 3: Activity Diagram of Project

# 3. USE CASE REALIZATIONS
![Simulacrum Project](https://i.hizliresim.com/3pXY0O.png)

Figure 4: Simulacrum Project

## 3.1 Brief Description of Figure 4
Components of the Simulacrum Project are shown in the Figure 6. All designed systems are shown in the schematic above. These components work in interaction with each other and thanks to the sensors in the center.
### 3.1.1 GUI Design
**Device Sensor:** The device sensor is used to collect raw endpoint data from network devices. The final point information is collected from the ability to create profiles of devices. Profiling is the determination of the type of endpoint that is based on information collected from various Protocol packets from an endpoint during a connection to a network. The system's capacity to create profiles consists of 2 parts. Collector , collects endpoint data from network devices. The task of the analyzer is to specify the data processing and the type. The device sensor symbolizes the embedded collector process. As shown in the picture above, the profile system of the Cisco sensor and the path that the sensor follows in the context of other users are shown. A sensor capable device collects end device information from network devices using the Cisco Discovery Protocol, LLC and DHCP protocols, which are statically configured filters, and opens that information in the context of a registered customer's access session. The access session represents the connection of the end device to the network device. The device sensor has internal and external clients. Internal clients include 4 different components. The component device classifier, the Atm switch processor, the msi proxy, and the energy wise. Another name of the external client is the identity services engine (ISE). The ISE uses some radius operations to calculate endpoint data and performs calculations. Accounting messages containing profile data are generated with profile events and Other session-related data, such as session events and MAC address and input port, and sent to internal and external users. Device sensor port security protects the switch against memory exhaustion and deadlock during sudden or unintentional denial of service attacks (DoS) attacks. The sensor limits the maximum device monitoring session to limit 32.
### 3.1.2 Environment Design
This device, which is very small in environmental design, can be easily installed into all systems. The purpose of this system is to provide the user with the correct information in the easiest and fastest way by getting correct information from the system. The basic components of the system are the inputs and outputs that are received and transmitted. The system moves in this direction.One is to operate the system properly in accordance with the user's request.
### 3.1.3 Sound Editing
The system has a small sound design module. The system is normally a silent system, but if there is a fault in the calculations or in the absorber, this sound will warn the user with a high sound.
### 3.1.4 Characteristic Mechanic Design
This software and design module enables to use the best quality, reliable and up-to-date electronic systems by using various system sensors. The software is important in today's technology. CISCO makes our life easier thanks to the quality sensors developed.

