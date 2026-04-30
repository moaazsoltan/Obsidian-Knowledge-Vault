---
tags:
aliases:
created: 2025-12-22 21:56:01
modified: 2026-02-09 14:21:15
visit-later: true
parent:
uid:
---
# Robotaksi Task

> Moaaz Soltan - 0537 427 0702
## 1. Research Questions on Autonomous Systems
- **Node:** A running program (process / task /microservice) in ROS that does one job (e.g., “read LiDAR”, “detect objects”, “control steering”). Single Resposibility components design pattern
- **Topic:** A named “channel” for **streaming data**. Nodes publish messages to a topic and other nodes would susbcribe to recieve information. (Similar to a Publisher /Subscriber design pattern or the Observer pattern). These generally tend to be asynchronous in real application.
- **Service:** A **request/response** design pattern interaction (like a function call over the network). One node calls a service, another node replies.

## Explain why the Robot Operating System (ROS) is the standard choice for developing autonomous vehicles. What problem does it solve?
Just like any other operating system it essentially solves the issues of different modules, sensors, services and nodes communicating with each other. It standardises communication protocols and encapsulates the necessary drivers for hardware to operate correctly with their respective adapters  / ports for programming. 
## Sensors relevant to autonomous Driving - Strengths and Failure Modes

| Sensor   | Data  Provided                                                                                                                      | Functionality                                                                   | Strengths                                                            | Failure Modes                                                                                                         |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| LiDAR    | 3D point cloud (distance measurements of surrounding space)                                                                         | Obstacle detection. Matching scans to an existing mapping for navigation        | Accurate 3D heometry, mapping and obstacles distance                 | unideal weather affects performance                                                                                   |
| Camera   | 2D images                                                                                                                           | Image Processing  / Computer vission / Depth if utilising a stero camera        | low cost, rich source of semantic info                               | Mono: glare, shadows, overexposure, rain, bad lighting<br>Stero: Depth degrades in low textures / reflective surfaces |
| Radar    | Range/ relative velocity of targets / bjects.                                                                                       | Detect other vehicles and how fast they are moving (doppler velocty)            | Functions despite metrological changes                               | Can confuse multiple close objects.                                                                                   |
| IMU      | Measures accelerations and angular velocity using accelerometer and gyroscopes                                                      | dead-reckoning, stabilisation (filter noisy sensors, speed bumps), localisation | excellent motion sensing, covers gaps where other sensors might fail | Bias accumulation, vibration sensitivity, requires calibration / filtering                                            |
| GPS      | Lat and altitude (global positioning) could include nonce data such as timestamps                                                   | Global Localisation and route-level navigation                                  | Can be very accurate outdoors                                        | Tunnels, multipaths in cities, signal loss, jamming and prone to interference                                         |
| Encoders | Depends on context. <br>Encoding non-numerical data for digital processing<br>OR<br>Encoding specific inputs such as wheel rotation | Process data for low-level control feedback or motion estimation.               | Great for control feedback                                           | Drift / slips                                                                                                         |

## Map each sensor to modules: Perception, Localization, Mapping, Control (and why)
- **Perception:** Camera, LiDAR, Radar : detect/track obstacles, lanes, signs.
- **Localization:** IMU, Encoders + GPS (+ LiDAR/Camera sometimes):  estimate vehicle pose (position + orientation).
- **Mapping:** LiDAR, Camera: build or update maps (point cloud/feature maps/occupancy).
- **Control:** Encoders, IMU: feedback signals for speed/heading stabilization; controllers use these to correct actuation.

## Path planning algorithms
A path planning algorithm is an algorithm offers an arrangements to traverse a path given current state, map/graph, goal and constraints. The produce route must be collision free and feasible. Vehicle this would include 2 layers:
- Global: Roads-scale routing
- Local: avoid dynamic obstacles. Would replan iteratively as the state of environment changes
In the simplest form this could a graph of nods and edges. A very prominent algorithm is Dijkstra which is used to minimise the total cost of navigating a specific graph with predetermined non-negative costs. it doesn't utilise a heuristic. On the other hand, A* is a similar algorithm functionality but it uses a heuristic to find an optimal path more efficiently than Dijkstra.


## Why is it important to transform data between these frames? What might go wrong if we treat the Lidar's position as the centre of the car?
We must account for physical outsets in the vehicles dimensions and placement of the sensors. What could go wrong if we don't account for those offsets is collisions due to miscomputations not using the real values.

## 2. Code Implementation
```python
import random
from abc import ABC, abstractmethod

# Abstract Class / Interface
# Createa a common inteface for sensors
class ISensor(ABC):

    @abstractmethod
    def get_reading(self):
        return 1

# Concrete Class
class Sensor(ISensor):
    def __init__(self):
        ...
    
    def get_reading(self):
        return random.randint(0,100)

# Cooncrete SmartCar Class 
class SmartCar:
    SAFE_DISTANCE = 10

    # Consutrctor
    def __init__(self, sensor:Sensor):
        # For more realistic application sensors would be a list and we would call
        # get_reading() for every sensor prior in the list before taking actions
        self.sensor = sensor
        self.speed = 0

    # Safety check
    # In a ore realistic appliaction this would be inside a rule engine singleton class instance.
    def __is_safe(self):
        reading = self.sensor.get_reading()
        print(f"Sensor reading is {reading}")
        return reading > self.SAFE_DISTANCE

    # Drive zaction
    def drive(self, target_speed):
        if not self.__is_safe():
            self.speed = 0
            print("Smart Car has Emergency Stopped!")
            return
        self.speed = target_speed
        print(f"Smart Car speed set to {target_speed}")


def main():
    distance_senor = Sensor()
    smart_car = SmartCar(distance_senor)


    while True:
        user_input = input("Insert desired target speed (or 'q' to quit): ").strip()
        if user_input.lower() == "q":
            break
        try:
            speed = float(user_input)
        except ValueError:
            print("Please enter a valid number or 'q'.")
            continue
        smart_car.drive(speed)



if __name__ == "__main__":
    main()
```

![[Obsidian_Management/attachments/Pasted image 20251223005637.png]]


## 3. To know you more
- I am a software engineer and currently studying Cybersecurity. I most comfortable working in either software architecture, design and modelling or actual software programming. Ideally my preference is the more software intensive roles. I would say I'd be best suited for **System Integration / Planning**, with a supportive role in Localisation because I have the most experience in backend engineering and enjoy building clean, modular systems with clear interfaces, good observability (logging/metrics). I am most comfortable with Python, C++ and C#.
- I already actively  use Linux on a regular basis and I am fairly comfortable with it. 
- I find a remote set up more ideal on the whole, so I have got no objections.
- I am comfortable with self learning so long as there is a clear premise as to what I should focus on and some some support / guidance from the team to help me bridge knwoledge gaps.
- No questions. 
- Insha Allah :)!
