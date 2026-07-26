# Day 2 Notes

## What is a Drone?
A drone is an Unmanned Aerial Vehicle (UAV). It flies without an onboard human pilot. Operators control them remotely using a handheld transmitter, a smartphone app, or pre-programmed autonomous flight paths guided by GPS.

---

## Types of Drones
Drones are categorized by their physical structure and how they generate aerodynamic lift:

- **Multi-Rotor**: Drones with multiple spinning blades (for example, quadcopters with 4 rotors and hexacopters with 6 rotors).
- **Fixed-Wing**: Drones built with a rigid, airplane-like wing structure.
- **Single-Rotor**: Drones resembling traditional helicopters with one main rotor and a small tail rotor.
- **Hybrid VTOL (Vertical Takeoff and Landing)**: Drones combining multi-rotor wings for vertical takeoff and fixed wings for forward flight.

---

## Key Differences Between Drone Types

| Feature | Multi-Rotor | Fixed-Wing | Single-Rotor | Hybrid VTOL |
|---|---|---|---|---|
| Takeoff Method | Vertical (no runway needed) | Requires runway or launcher | Vertical (no runway needed) | Vertical (no runway needed) |
| Flight Mechanism | Constant rotor thrust | Forward speed creates wing lift | Single main rotor thrust | Rotors lift; wings glide |
| Hover Capability | Excellent | None (must stay moving) | Excellent | Good (only during takeoff) |
| Flight Time | Short (typically 20–45 mins) | Long (several hours) | Medium-Long (up to 1–2 hours) | Long (combines both styles) |
| Payload Capacity | Low to Medium | Medium | High (heavy equipment) | Medium |
| Best Used For | Aerial video, close inspections | Large-scale mapping, surveying | Heavy cargo, specialized sensing | Long-range mapping in tight areas |

---

## Basic Components of Drones

### 1. Core Structural Components

- **Frame**: The skeleton that holds all parts together. It is typically made of lightweight carbon fiber or plastic.
- **Landing Gear**: Structure that protects the drone's underside during touchdowns.

### 2. Propulsion System

- **Motors**: Provide the rotational power. Multi-rotors use brushless motors for durability and speed control.
- **Propellers (Rotors)**: Spin to push air down, creating the thrust and lift needed to fly.
- **Electronic Speed Controllers (ESCs)**: Electronic speed regulators that tell each motor how fast to spin based on pilot commands.

### 3. Flight Brain and Navigation

- **Flight Controller**: The central processing unit (the "brain"). It calculates stabilizing maneuvers thousands of times per second.
- **IMU (Inertial Measurement Unit)**: Onboard sensors (gyroscopes and accelerometers) that monitor tilt, orientation, and balance.
- **GPS Module**: Connects to satellites to track coordinates, enable position holding, and execute automatic Return-to-Home functions.

### 4. Power and Communication

- **Battery**: The fuel source. Most drones use high-capacity Lithium Polymer (LiPo) batteries.
- **Receiver**: The onboard antenna that captures radio signals from the pilot's handheld controller.
- **Transmitter (Controller)**: The handheld device used by the pilot to steer, accelerate, and control the drone.

---

## Visual Reference

![Drone Types Comparison](./drone-types-comparison.png)

*Add the actual image file `drone-types-comparison.png` to the same folder when available.*
