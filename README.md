# Automated Parking Lot Management System

## Overview

The Automated Parking Lot Management System is designed to monitor parking availability and manage vehicles entering and exiting a parking lot. The system uses three Arduino microcontrollers that communicate with each other to track available parking spaces and prevent vehicles from entering when the parking lot is full.

## Materials Used

- Arduino Uno R3
- C/C++
- I2C Communication
- LCD Display
- Servo Motors
- Ultrasonic Sensors
- LEDs and Push Buttons

## System Design

The system consists of a central hub and two gate controllers. The central hub keeps track of the available parking spaces and displays the current parking status on an LCD screen. The gate controllers communicate with the central hub to request vehicle entry and report vehicles entering or exiting.

The parking lot has a maximum capacity of 10 vehicles.

## My Contributions

My main responsibility was developing the central hub. I worked on managing parking availability, programming the LCD display, implementing communication between the Arduino boards, and using LEDs to indicate the parking lot's status.

I also collaborated with my teammates to integrate the gate controllers with the central hub and troubleshoot communication issues.

## Challenges and Problem Solving

One challenge we encountered was keeping the parking count accurate when vehicles entered the parking lot. In some cases, the number of available spaces would increase again even after an entry was expected to be confirmed.

Troubleshooting this issue involved examining the communication between the gate controllers and the central hub, particularly how entry requests, confirmations, and cancellations were handled.

## Project Visuals

![Parking Lot Management System](IMG_5028.jpeg)

The image above shows my central hub in operation. The LCD displays 10 available parking spaces and an OPEN status. The green LED indicates that parking spaces are available.

## Reflection

This project helped me develop a better understanding of embedded systems, communication between microcontrollers, hardware integration, and teamwork. It also taught me the importance of testing individual components before integrating them into a larger system.
