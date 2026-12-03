# RoverLink 2WD

RoverLink-2WD is a DIY robotic buggy featuring a custom built two-wheel-drive (2WD) vehicle and a self built wireless transmitter.

The project uses **two ESP32 microcontrollers** for wireless communication between the transmitter and the buggy. It also features a **front-wheel steering mechanism powered by an MG995 servo motor**, providing directional control.

Both the vehicle and transmitter are independently designed, built, and assembled from scratch.

---

##  Features

-  **2WD Drive System** – Two-wheel-drive robotic vehicle.
-  **Custom-Built Transmitter** – Independently designed and assembled wireless controller.
-  **Dual ESP32 Architecture** – Two ESP32 boards handle wireless communication.
-  **Wireless Control** – Wireless communication between the transmitter and buggy.
-  **Front-Wheel Steering** – Steering mechanism controlled by an MG995 servo motor.
-  **Servo-Based Direction Control** – Controls the front steering mechanism for turning.
-  **Custom Chassis** – DIY mechanical structure and assembly.



##  Hardware Components

| Component | Purpose |
|---|---|
| 2 × ESP32 | Wireless communication and control |
| DC Motors | Vehicle propulsion |
| Motor Driver | DC motor control |
| MG995 Servo Motor | Front-wheel steering |
| Battery | Power supply |
| Custom Transmitter | Wireless vehicle control |
| DIY Chassis | Mechanical structure |


##  Wireless Communication Architecture

RoverLink 2WD uses two ESP32 microcontrollers:

1. **Transmitter ESP32:** Reads user control inputs and sends commands wirelessly.
2. **Receiver ESP32:** Receives commands and controls the buggy's motors and steering mechanism.



##  Steering Mechanism

The buggy uses a front-wheel steering mechanism powered by an **MG995 servo motor**.

- The servo controls the front steering assembly.
- Steering direction changes according to the received control commands.
- Provides directional control independently of the rear-wheel drive system.
