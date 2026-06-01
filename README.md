# Smart Seat-Belt Usage Detection System for Vehicles

## Overview

The Smart Seat-Belt Usage Detection System is designed to improve vehicle safety by ensuring that passengers are actually wearing their seat belts. Traditional seat-belt reminder systems only verify whether the buckle is locked, which allows users to bypass safety mechanisms using fake buckle clips. This project overcomes that limitation by combining RFID-based buckle authentication with FSR (Force Sensitive Resistor) sensing.

## Problem Statement

Many drivers and passengers fail to wear seat belts correctly, while some use fake buckle clips to disable seat-belt warning systems. Existing vehicle safety systems cannot distinguish between genuine seat-belt usage and fake buckle engagement, resulting in a false sense of safety and increased accident risk.

## Proposed Solution

The proposed system verifies real seat-belt usage through two independent checks:

1. RFID Authentication

   * An RFID reader is installed inside the seat-belt holder.
   * A passive RFID tag is embedded inside the original seat-belt buckle.
   * Only the genuine buckle can be authenticated.

2. FSR-Based Physical Detection

   * An FSR sensor detects the physical engagement and pressure of the seat belt.
   * Ensures that the belt is actually being worn.

The system validates both conditions before confirming proper seat-belt usage.

## Objectives

* Prevent fake seat-belt buckle usage.
* Detect genuine seat-belt engagement.
* Improve passenger safety.
* Provide reliable real-time monitoring.
* Support integration with existing vehicle safety systems.

## Components Used

* Arduino Uno
* MFRC522 RFID Reader
* RFID Tag
* FSR (Force Sensitive Resistor) Sensor
* Buzzer
* LED Indicators
* Connecting Wires
* Power Supply

## Working Principle

1. The RFID reader scans the buckle.
2. The RFID tag authenticates the original seat belt.
3. The FSR sensor detects physical belt engagement.
4. The microcontroller evaluates both inputs.
5. If both conditions are satisfied, the seat belt is considered properly worn.
6. If either condition fails, an alert is triggered.

## Advantages

* Prevents fake buckle bypassing.
* Detects actual seat-belt usage.
* Low-cost implementation.
* Reliable and accurate operation.
* Easy integration with existing vehicles.
* Enhances passenger safety.

## Applications

* Passenger Cars
* Commercial Vehicles
* Public Transportation
* Fleet Management Systems
* Automotive Research Projects
* Intelligent Transportation Systems

## Future Enhancements

* Mobile application integration.
* Cloud-based safety monitoring.
* Driver behavior analytics.
* AI-based occupant safety monitoring.
* Vehicle ignition lock until seat-belt compliance.




## Authors

 Anudharsan R R


## License
# Smart Seat-Belt Usage Detection System for Vehicles

## Overview

The Smart Seat-Belt Usage Detection System is designed to improve vehicle safety by ensuring that passengers are actually wearing their seat belts. Traditional seat-belt reminder systems only verify whether the buckle is locked, which allows users to bypass safety mechanisms using fake buckle clips. This project overcomes that limitation by combining RFID-based buckle authentication with FSR (Force Sensitive Resistor) sensing.

## Problem Statement

Many drivers and passengers fail to wear seat belts correctly, while some use fake buckle clips to disable seat-belt warning systems. Existing vehicle safety systems cannot distinguish between genuine seat-belt usage and fake buckle engagement, resulting in a false sense of safety and increased accident risk.

## Proposed Solution

The proposed system verifies real seat-belt usage through two independent checks:

1. RFID Authentication

   * An RFID reader is installed inside the seat-belt holder.
   * A passive RFID tag is embedded inside the original seat-belt buckle.
   * Only the genuine buckle can be authenticated.

2. FSR-Based Physical Detection

   * An FSR sensor detects the physical engagement and pressure of the seat belt.
   * Ensures that the belt is actually being worn.

The system validates both conditions before confirming proper seat-belt usage.

## Objectives

* Prevent fake seat-belt buckle usage.
* Detect genuine seat-belt engagement.
* Improve passenger safety.
* Provide reliable real-time monitoring.
* Support integration with existing vehicle safety systems.

## Components Used

* Arduino Uno
* MFRC522 RFID Reader
* RFID Tag
* FSR (Force Sensitive Resistor) Sensor
* Buzzer
* LED Indicators
* Connecting Wires
* Power Supply

## Working Principle

1. The RFID reader scans the buckle.
2. The RFID tag authenticates the original seat belt.
3. The FSR sensor detects physical belt engagement.
4. The microcontroller evaluates both inputs.
5. If both conditions are satisfied, the seat belt is considered properly worn.
6. If either condition fails, an alert is triggered.

## Advantages

* Prevents fake buckle bypassing.
* Detects actual seat-belt usage.
* Low-cost implementation.
* Reliable and accurate operation.
* Easy integration with existing vehicles.
* Enhances passenger safety.

## Applications

* Passenger Cars
* Commercial Vehicles
* Public Transportation
* Fleet Management Systems
* Automotive Research Projects
* Intelligent Transportation Systems

## Future Enhancements

* Mobile application integration.
* Cloud-based safety monitoring.
* Driver behavior analytics.
* AI-based occupant safety monitoring.
* Vehicle ignition lock until seat-belt compliance.

## Repository Structure

```text
Smart-Seat-Belt-Usage-Detection-System/
│
├── README.md
├── PPT/
├── Block_Diagram/
├── Circuit_Diagram/
├── Arduino_Code/
├── References/
└── Report/
```

## Authors

* Anudharsan R R
* Harish E

## License

This project is developed for educational and research purposes.


This project is developed for educational and research purposes.
