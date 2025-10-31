## Arduino-Based Radar Project
## Abstract

This project presents the design and implementation of an Arduino-Based Radar System capable of detecting and displaying the position of nearby objects within a given range. The system uses an ultrasonic sensor mounted on a servo motor that continuously scans an area, while an Arduino Uno microcontroller processes the data and visualizes it on a computer screen using Processing software.

The radar system detects obstacles by emitting ultrasonic pulses and measuring the time it takes for the echo to return. This time delay is converted into distance, allowing the radar to determine how far an object is located. The results are then displayed as a live radar interface on the computer, showing objects as blips on a semicircular grid.

This project demonstrates how basic electronics and embedded systems can mimic real radar principles in a simplified form. The system has applications in robotics, security, and autonomous navigation, and serves as a great learning project for understanding distance measurement, motion control, and real-time visualization.

## Introduction

Radar (Radio Detection and Ranging) is a system that uses electromagnetic waves to detect the distance, speed, and direction of objects. From aviation to maritime navigation and defense systems, radar plays a crucial role in modern technology. However, traditional radar systems are complex and expensive. This project aims to replicate the basic concept of radar using simple, low-cost components and open-source technology.

In this Arduino-based radar project, we use an ultrasonic sensor instead of radio waves to detect objects. The sensor emits sound waves that are inaudible to humans and measures the time taken for the sound to reflect back from an object. This data is processed by an Arduino board and visualized in real-time on a computer display.

The goal is to design a miniature, affordable radar prototype that demonstrates the working principles of object detection and scanning. Such systems can be further developed into smart obstacle detection systems for robots, parking sensors, or security alarms.

This project not only introduces the fundamentals of radar systems but also helps students understand the integration of hardware and software, sensor-based data processing, and real-time graphical representation.

## Objectives

The main objectives of this project are:

1. To design a cost-effective radar system using Arduino and ultrasonic sensing technology.

2. To detect the distance and position of objects within a specified range.

3. To visualize the detected objects graphically on a computer screen.

4. To demonstrate the use of servo motors for rotational scanning.

5. To understand real-world applications of radar principles in robotics and automation.


## Components Used

1. Arduino Uno: Acts as the central processing unit, controlling sensors and servo movement.
2. HC-SR04 Ultrasonic Sensor: Sends and receives ultrasonic pulses to detect obstacles.
3. Servo Motor (SG90): Rotates the ultrasonic sensor across a defined angle for scanning.
4. USB Cable: Connects Arduino to the computer for data transfer and power.
5. Processing IDE (Software): Displays radar-like graphics based on the sensor data received from Arduino.
6. Jumper Wires & Breadboard: Used to connect the components securely.
7. Power Supply (5V): Powers the Arduino and connected peripherals.

## Circuit Design

The radar circuit connects the HC-SR04 ultrasonic sensor and SG90 servo motor to the Arduino Uno. The servo motor is responsible for rotating the sensor from 0° to 180° and back, enabling the system to scan a semicircular area.

The HC-SR04 sensor has four pins — VCC, Trig, Echo, and GND. The Trig and Echo pins are connected to two digital pins on the Arduino (for example, pins 9 and 10). The servo’s signal pin is connected to another digital pin (e.g., pin 11), while both components share the same power and ground connections.

When the servo rotates the sensor, the Arduino triggers the ultrasonic module to send sound pulses. By calculating the time taken for the echo to return, it determines the distance to an object. The distance and angle are then transmitted to the computer via USB, where the Processing IDE visualizes the data as a live radar display.
## Output
After uploading the code, the servo motors start running from 0 to 180 degrees and again back to 0 degrees. An ultrasonic sensor also rotates along with the servo as it is mounted on the motor.

Now, open the processing application and paste the above code. In this code, update the COM port number where your Arduino board is connected.

Now, run this processing code. If your code is right, then you will get a new window. This is the graphical representation of data from the ultrasonic sensor, which is represented on a radar-type display.

If an ultrasonic sensor detects any object within its range, you can see the same in the graphical representation. The below gif shows the output of the Arduino radar project.

