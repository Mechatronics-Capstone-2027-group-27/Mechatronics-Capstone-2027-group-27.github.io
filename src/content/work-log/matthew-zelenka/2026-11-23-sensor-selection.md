---
title: "Avionics Sensor Selection and Power for Pixhawk 6c"
date: 2026-11-23
author: matthew-zelenka
collaborators:
  - nitya-singh
timeCommitted: 4
hoursByMember:
  matthew-zelenka: 2
  nitya-singh: 2
contributions:
  matthew-zelenka: |+
    ## IMU, GPS and Power Module Research

    Following the selection of the Holybro Pixhawk 6C and ArduPilot, I investigated the core sensors required for reliable fixed-wing operation of the glider.

    I examined the Pixhawk 6C’s on-board inertial sensors (dual IMUs, magnetometer and barometer) and assessed whether external IMU/compass modules were necessary. I then evaluated GPS options, focusing on the Holybro M9N/M10 GPS V2 series. Finally I reviewed power modules compatible with the Pixhawk 6C’s analogue power ports, including the Holybro PM02 V3 12S.

    The goal was to select sensors that are fully supported by ArduPlane, provide good redundancy where it matters, and keep the overall avionics architecture simple for the low-altitude prototype phase.

  nitya-singh: |+
    ## Airspeed, Angle-of-Attack and Temperature Sensor Research

    I researched airspeed sensors (with pitot tubes), angle-of-attack sensing options and temperature measurement for the glider.

    For airspeed I compared common digital sensors used with Pixhawk and ArduPilot (MS4525DO, DLVR-based modules and AS1318C). I also looked at commercial and DIY approaches for angle-of-attack measurement, noting that ArduPilot does not yet have mature native support for many commercial AoA sensors. Temperature sensing was reviewed both as a stand-alone requirement and as a secondary measurement already available from several airspeed and barometric sensors.

    Recommendations were made with the Pixhawk 6C’s available I2C, CAN and analogue interfaces in mind.
draft: false
---

# Avionics Sensor Selection for Pixhawk 6C

**Flight controller:** [Holybro Pixhawk 6C](https://holybro.com/products/pixhawk-6c)  
**Flight-control software:** ArduPilot (ArduPlane)
**Purpose:** Evaluation and selection of avionic sensors and power conversion modules

## 1. Introduction

With the Holybro Pixhawk 6C and ArduPilot selected, the next task was to choose the supporting sensors required for reliable fixed-wing flight and a way to convert power from a battery for the controller.

The sensors considered were:

- Gyroscope / IMU (and associated magnetometer / barometer)
- GPS / GNSS module
- Airspeed sensor + pitot tube
- Angle-of-attack (AoA) sensor (optional)
- Temperature sensor
- Power module and voltage regulation

All candidates were evaluated for direct compatibility with the Pixhawk 6C’s interfaces (I2C, CAN, UART, analogue power ports) and for native ArduPilot support.

## 2. Evaluation Approach

Sensors were assessed against the following practical criteria:

- Native ArduPilot / ArduPlane support
- Compatibility with Pixhawk 6C connectors and protocols
- Accuracy and noise performance for fixed-wing use
- Redundancy or failure robustness
- Installation complexity and mass
- Cost and availability
- Future expandability

Where multiple strong options existed, two or three candidates were short-listed and a preferred choice identified.

## 3. Sensor Categories and Candidates

### 3.1 Gyroscope / IMU

The Pixhawk 6C already contains a capable dual-IMU architecture:

- Primary / secondary accel/gyro (typically ICM-42688-P + BMI088 or equivalent depending on hardware revision)
- On-board magnetometer (IST8310)
- Barometer (MS5611)
- Temperature-controlled IMUs with vibration isolation

**Candidates considered:**

1. **Use the on-board dual IMUs only** (recommended baseline)
2. External high-quality IMU/compass module for additional redundancy
3. Separate external magnetometer only (common practice to reduce magnetic interference)

**Recommendation:**  
Rely on the Pixhawk 6C’s built-in dual IMUs for the prototype. Mount the flight controller carefully to minimise vibration and magnetic interference. Add an external magnetometer (usually integrated with the GPS) as standard practice. An extra external IMU is not required at this stage but remains an option for later high-reliability configurations.

### 3.2 GPS / GNSS

**Candidates:**

1. **[Holybro M9N GPS V2 (IP67)](https://holybro.com/products/m9n-m10-gps-v2)** – multi-constellation, ~1.5 m CEP, IST8310 compass, robust housing
2. **[Holybro M10 GPS V2 (IP67)](https://holybro.com/products/m9n-m10-gps-v2)** – similar form factor, slightly lower accuracy (~2.0 m CEP), lower cost
3. Higher-end RTK modules (e.g. H-RTK F9P) – centimetre-level accuracy but unnecessary for the current low-altitude prototype

**Recommendation:**  
**[Holybro M9N GPS V2](https://holybro.com/products/m9n-m10-gps-v2)**. It offers better accuracy than the M10, includes a compass, has an IP67 rating useful for outdoor testing, and is fully supported by current ArduPilot firmware. The M10 remains a viable lower-cost alternative if budget is tight.

### 3.3 Airspeed Sensor and Pitot Tube

Digital sensors are strongly preferred over older analogue designs.

**Candidates:**

1. **MS5525DSO-based digital airspeed sensor** (Holybro / generic) – widely supported, good accuracy, I2C  
   Example: [Holybro Digital Airspeed Sensor](https://holybro.com/collections/sensors/products/digital-air-speed-sensor-standard?variant=46520882397373)
2. **DLVR-based digital / DroneCAN airspeed sensor** (Holybro or Matek) – higher precision, excellent temperature behaviour, optional CAN interface
3. **AS1318C digital airspeed sensor** – solid alternative with good temperature compensation

**Recommendation:**  
The Holybro ***MS5525DSO-based digital airspeed sensor** is selected as the preferred option due to its wide operating temperature range, high-resolution pressure measurement, integrated temperature compensation, and established compatibility with digital flight-control systems.

The extended operating temperature range of -40°C to +125°C is particularly advantageous for aircraft operating in cold-weather environments.

A compatible pitot-static tube, such as the PT40 or PT60, should be paired with the sensor and mounted in clean, undisturbed airflow to ensure reliable airspeed measurements.

### 3.4 Angle-of-Attack (AoA) Sensor

ArduPilot currently has limited native support for commercial AoA sensors. Options examined:

1. **DIY magnetic vane sensor** (e.g. AS5600 or similar rotary magnetic encoder + lightweight vane) – commonly used by experimenters
2. Commercial multi-hole probes or specialised UAV AoA sensors (higher cost, more complex integration)
3. Software estimation of AoA from the existing AHRS / airspeed / inertial data (no extra hardware)

**Recommendation:**  
Defer a physical AoA sensor for the initial prototype. Use ArduPilot’s existing attitude and airspeed data for an estimated angle of attack. If experimental AoA measurement becomes important later, a simple DIY magnetic vane can be developed and interfaced via I2C or CAN.

### 3.5 Temperature Sensor

Temperature data is already available from:

- The airspeed sensor (many digital units include a temperature reading)
- The on-board barometer and IMU temperature sensors

**Candidates for a dedicated external sensor:**

1. Rely on existing sensor temperatures (recommended for the prototype)
2. Simple digital temperature sensor on I2C
3. Thermistor on an analogue pin (less preferred)

**Recommendation:**  
Use the temperature reporting already provided by the chosen airspeed sensor and the Pixhawk’s internal sensors. A dedicated external temperature sensor is low priority unless specific thermal characterisation of the airframe or battery is required later.

### 3.6 Power Module and Voltage Regulation

The Pixhawk 6C uses **analogue** power-module ports.

**Candidates:**

1. **[Holybro PM02 V3 12S](https://holybro.com/products/pm02-v3-12s-power-module)** – analogue voltage & current sensing, 5.2 V / 3 A regulated output for the flight controller, supports up to 12S, simple and inexpensive
2. Higher-current or digital power modules (PM02D etc.) – not required for the 6C and generally aimed at other Pixhawk variants
3. Separate high-current BEC / regulator for servos (mandatory regardless of power module choice)

**Recommendation:**  
**[Holybro PM02 V3 12S](https://holybro.com/products/pm02-v3-12s-power-module)** for powering the flight controller and providing battery voltage/current telemetry. Servos must be powered from a separate, adequately sized BEC or regulated supply to avoid brown-outs and electrical noise on the flight-controller rail.

## 4. Summary of Preferred Sensors + Controller Power

| Function                    | Preferred Choice                                      | Product Link |
|----------------------------|-------------------------------------------------------|--------------|
| IMU / Gyro                 | Pixhawk 6C on-board dual IMUs                         | [Pixhawk 6C](https://holybro.com/products/pixhawk-6c) |
| GPS                        | Holybro M9N GPS V2 (IP67)                             | [M9N / M10 GPS V2](https://holybro.com/products/m9n-m10-gps-v2) |
| Airspeed + Pitot           | MS5525DSO + suitable pitot                            | [Holybro Sensors](https://holybro.com/collections/sensors/products/digital-air-speed-sensor-standard?variant=46520882397373) |
| Angle of Attack            | Deferred (software estimate for now)                  | — |
| Temperature                | From airspeed sensor + internal sensors               | — |
| Power Module               | Holybro PM02 V3 12S                                   | [PM02 V3 12S](https://holybro.com/products/pm02-v3-12s-power-module) |

## 5. Conclusion

The recommended sensor suite is deliberately conservative and fully compatible with the Holybro Pixhawk 6C and ArduPlane. It provides the essential measurements for a stable fixed-wing prototype (attitude, position, airspeed and battery state) while keeping complexity and cost under control.

The [Holybro M9N GPS V2](https://holybro.com/products/m9n-m10-gps-v2) and [PM02 V3 power module](https://holybro.com/products/pm02-v3-12s-power-module) align well with the existing Holybro-centric hardware choice. A modern digital airspeed sensor completes the core set. Angle-of-attack and dedicated temperature sensing can be added later if the experimental programme requires them.

This selection gives a solid, supportable foundation for the next phase of integration and ground testing.
