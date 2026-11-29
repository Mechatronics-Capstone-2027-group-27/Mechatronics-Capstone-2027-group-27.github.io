---
title: "flight controller hardware selection"
date: 2026-11-20
author: matthew-zelenka
collaborators:
  - nitya-singh
timeCommitted: 4
hoursByMember:
  matthew-zelenka: 2
  nitya-singh: 2
contributions:
  matthew-zelenka: |+
    ## Pixhawk 6C Research and Evaluation Framework

    Following the selection of ArduPilot as the preferred flight-control software, I investigated suitable hardware platforms that could support ArduPlane on a fixed-wing glider.

    I focused primarily on the Holybro Pixhawk 6C, examining its STM32H743 processor, sensor architecture, IMU redundancy, peripheral connectivity and ArduPilot compatibility. Particular attention was given to how well it would support the four primary control surfaces (left aileron, right aileron, elevator and rudder) and future experimental development.

    I also established the evaluation criteria used for the comparison, prioritising ArduPilot compatibility, fixed-wing suitability, processing capability, sensor redundancy, servo connectivity, expandability and overall development flexibility. Weight was given to reliability and future expansion rather than minimising controller mass.

    ## Final Selection and Architecture

    After reviewing the comparative results, I selected the Holybro Pixhawk 6C as the recommended flight controller. A key factor in this decision was its strong compatibility with both of our top two software candidates (ArduPilot and PX4). This preserves flexibility if the project later revisits PX4 while still providing an excellent foundation for ArduPlane.

  nitya-singh: |+
    ## Matek H743-Wing V3 and Cube Orange+ Research

    I investigated the Matek H743-Wing V3 and the CubePilot Cube Orange+ as alternative flight-controller options for the glider.

    For the Matek H743-Wing V3 I examined its fixed-wing-oriented layout, integrated power-management features, servo output arrangement, compact form factor and ArduPilot support. The board is attractive for weight-conscious installations and provides dual IMU redundancy. However, the Pixhawk 6C offers additional sensor management features, including integrated vibration isolation and IMU temperature control.

    For the Cube Orange+ I researched its modular carrier-board architecture, multi-IMU sensing, peripheral expandability and suitability for more complex experimental avionics. While powerful, the additional cost and integration complexity make it less ideal for the initial low-altitude prototype.

    ## Comparative Assessment

    I contributed to the side-by-side comparison of the three boards, highlighting differences in modularity, installation footprint, sensor redundancy and fixed-wing integration. The results showed that while the Matek board is compact and the Cube Orange+ is highly expandable, the Pixhawk 6C offers the most balanced combination of redundancy, connectivity and development practicality for the current phase of the project.
draft: false
---
**Flight-control software:** ArduPilot (ArduPlane)
**Purpose:** Evaluation and selection of flight controller hardware

## 1. Introduction

Following the selection of ArduPilot as the preferred flight-control software, the next step was to identify suitable hardware capable of supporting the aircraft’s control requirements and future experimental development.

The aircraft is a conventional fixed-wing glider that uses four primary control servos:

- Left aileron
- Right aileron
- Elevator
- Rudder

The selected flight controller must provide adequate processing capability, sensor integration, input/output connectivity and full compatibility with ArduPilot. Compatibility with our second-ranked software candidate (PX4) was also treated as an important secondary consideration so that the hardware choice does not lock the project into a single software stack.

Three flight controllers were evaluated:

1. Holybro Pixhawk 6C  
2. Matek H743-Wing V3  
3. CubePilot Cube Orange+

## 2. Evaluation Criteria

The boards were assessed against the following criteria:

| Criterion                    | Importance |
|-----------------------------|------------|
| ArduPilot compatibility     | Critical   |
| Fixed-wing support          | Critical   |
| Processing capability       | High       |
| IMU and sensor redundancy   | High       |
| Servo output connectivity   | High       |
| Power-management integration| High       |
| Expandability               | High       |
| Development flexibility     | High       |
| Hardware ecosystem          | High       |
| Physical size and weight    | Medium     |

Reliability and future expandability were prioritised over minimising the mass of the flight controller itself.

## 3. Hardware Candidates

### 3.1 Holybro Pixhawk 6C

**Manufacturer:** Holybro  
**Product:** Pixhawk 6C

The Pixhawk 6C is an autopilot flight controller based on the STM32H743 processor. It is designed for autonomous aircraft applications and is fully supported by ArduPilot (and also by PX4).

**Key technical characteristics:**

- STM32H743 processor running at 480 MHz  
- 2 MB internal flash, 1 MB RAM  
- Redundant inertial measurement units  
- Integrated sensor temperature management  
- Dedicated peripheral connections for GPS, telemetry, airspeed and receivers  
- Strong ArduPilot and PX4 compatibility  

**Advantages:**

- Excellent ArduPilot (and PX4) support  
- Dedicated autopilot hardware architecture with sensor redundancy  
- Extensive peripheral connectivity  
- Mature development ecosystem  
- Well suited to fixed-wing experimental aircraft  

**Disadvantages:**

- Higher cost than many compact flight controllers  
- Requires separate peripheral modules (GPS, power module, etc.)  
- Larger installation footprint than highly integrated wing controllers  

**Relevance to the glider:**  
The Pixhawk 6C offers a good balance of processing performance, sensor redundancy and connectivity. It is particularly attractive for an experimental aircraft where additional sensors and telemetry may be added during development.

### 3.2 Matek H743-Wing V3

**Manufacturer:** Matek Systems  
**Product:** H743-Wing V3

The Matek H743-Wing V3 is a compact flight controller designed specifically for fixed-wing aircraft. It uses the same STM32H743 processor family and integrates several electrical and peripheral connections intended for aircraft installations.

**Key technical characteristics:**

- STM32H743 processor  
- Fixed-wing-oriented board layout  
- Multiple servo outputs  
- Integrated power-management features  
- GPS and telemetry connectivity  
- ArduPilot compatibility  

**Advantages:**

- Compact design well suited to airframe installation  
- Fixed-wing-oriented hardware layout  
- Lower installation complexity for many configurations  
- Integrated peripheral and power-management connections  
- Attractive for weight-conscious aircraft  

**Disadvantages:**

- More limited IMU redundancy than the Pixhawk 6C or Cube Orange+  
- Smaller connectors and board layout require careful installation  
- Less modular than traditional Pixhawk-style systems  

**Relevance to the glider:**  
The H743-Wing V3 is an attractive option because it is purpose-designed for fixed-wing aircraft and offers a compact, integrated solution. For a large experimental airframe, however, its reduced sensor redundancy is a notable consideration.

### 3.3 CubePilot Cube Orange+

**Manufacturer:** CubePilot  
**Product:** Cube Orange+

The Cube Orange+ is a modular flight-control system. Unlike conventional single-board controllers, the Cube architecture separates the main autopilot module from its carrier board.

**Key technical characteristics:**

- High-performance STM32H7 processor architecture  
- Multiple inertial sensors  
- Modular carrier-board architecture  
- Extensive peripheral interfaces  
- Full ArduPilot (and PX4) compatibility  

**Advantages:**

- Highly modular architecture  
- Strong multi-IMU sensing  
- Excellent peripheral expandability  
- Suitable for complex experimental avionics installations  
- Established ArduPilot ecosystem  

**Disadvantages:**

- Higher purchase cost  
- Requires a compatible carrier board  
- Larger overall installation footprint (depending on carrier)  
- More complex hardware selection and integration  

**Relevance to the glider:**  
The Cube Orange+ is well suited to advanced experimental aircraft that need extensive avionics expansion. For the initial low-altitude prototype its additional cost and complexity are less justified.

## 4. Weighted Decision Matrix

### 4.1 Purpose of the Evaluation

Following the investigation of the three hardware candidates, a weighted decision matrix was developed to provide a structured comparison.

Each criterion was assigned a weighting based on its relative importance to the 5-metre glider prototype. The boards were then scored from 1 to 5:

| Score | Description     |
|-------|-----------------|
| 1     | Very poor       |
| 2     | Below average   |
| 3     | Adequate        |
| 4     | Good            |
| 5     | Excellent       |

The weighted score for each criterion was calculated using:

<p>S<sub>i</sub> = W<sub>i</sub> × R<sub>i</sub></p>

Where:

- <strong>S<sub>i</sub></strong> is the weighted score.
- <strong>W<sub>i</sub></strong> is the criterion weighting expressed as a decimal.
- <strong>R<sub>i</sub></strong> is the rating assigned to the software.

The final score was calculated by summing the weighted scores:

<p>S<sub>total</sub> = ∑ (W<sub>i</sub> × R<sub>i</sub>)</p>

The maximum possible score is 5.

### 4.2 Evaluation Criteria and Weightings

| Evaluation criterion              | Weight | Reason for inclusion |
|-----------------------------------|--------|----------------------|
| ArduPilot / PX4 compatibility     | 20%    | Must run the selected software and ideally remain compatible with the second-ranked option (PX4). |
| Fixed-wing suitability            | 15%    | Board must support conventional fixed-wing control surfaces and ArduPlane. |
| IMU / sensor redundancy           | 15%    | Redundant sensing improves robustness on an experimental aircraft. |
| Processing capability             | 10%    | Sufficient CPU and memory for ArduPlane and future experimental code. |
| Servo & peripheral connectivity   | 10%    | Must drive four primary servos plus GPS, telemetry, airspeed and receiver. |
| Expandability                     | 10%    | Ability to add sensors and modules as the project develops. |
| Power-management integration      | 5%     | Clean power delivery and monitoring reduce electrical risk. |
| Hardware ecosystem & support      | 5%     | Documentation, community and available peripherals reduce development friction. |
| Installation size / weight        | 5%     | Relevant but secondary for a 5-metre airframe. |
| Development practicality          | 5%     | Ease of initial setup and bench testing for the prototype phase. |
| **Total**                         | **100%** | |

Compatibility with both ArduPilot and PX4 received the highest weighting so that the hardware choice does not constrain future software decisions. Sensor redundancy and fixed-wing suitability were also given high weight because of the experimental nature of the glider.

### 4.3 Weighted Comparison Matrix
| Evaluation criterion              | Weight | Pixhawk 6C | Matek H743-Wing V3 | Cube Orange+ |
|-----------------------------------|--------|------------|--------------------|--------------|
| ArduPilot / PX4 compatibility     | 20%    | 5          | 4                  | 5            |
| Fixed-wing suitability            | 15%    | 5          | 5                  | 5            |
| IMU / sensor redundancy           | 15%    | 5          | 3                  | 5            |
| Processing capability             | 10%    | 5          | 5                  | 5            |
| Servo & peripheral connectivity   | 10%    | 5          | 5                  | 4            |
| Expandability                     | 10%    | 5          | 3                  | 5            |
| Power-management integration      | 5%     | 4          | 5                  | 4            |
| Hardware ecosystem & support      | 5%     | 5          | 4                  | 5            |
| Installation size / weight        | 5%     | 3          | 5                  | 2            |
| Development practicality          | 5%     | 5          | 4                  | 3            |
| **Weighted total (/5)**           | **100%** | **4.85**   | **4.20**           | **4.60**     |

**Note:** Scores are preliminary qualitative engineering assessments based on the research conducted. They are not measured performance benchmarks. Exact capabilities depend on hardware revision, carrier board (for the Cube) and firmware version.

### 4.4 Comparison Results

| Flight controller       | Weighted score |
|-------------------------|----------------|
| Holybro Pixhawk 6C      | 4.85           |
| CubePilot Cube Orange+  | 4.60           |
| Matek H743-Wing V3      | 4.20           |

The weighted evaluation ranks the Pixhawk 6C highest, followed closely by the Cube Orange+. The Matek H743-Wing V3 scores well on compactness and fixed-wing integration but loses points on sensor redundancy and long-term expandability.

The Pixhawk 6C’s advantages in dual-software compatibility, IMU redundancy and overall development practicality make it the strongest match for the current low-altitude prototype phase.

## 5. Detailed Comparison of the Leading Candidates

**Pixhawk 6C vs Matek H743-Wing V3**  
The Pixhawk 6C is a general-purpose autonomous flight controller with stronger sensor redundancy and a broader peripheral ecosystem. The Matek board is optimised for compact fixed-wing installations. For a 5-metre experimental glider where future expansion and sensor health monitoring are important, the Pixhawk 6C provides a stronger foundation.

**Pixhawk 6C vs Cube Orange+**  
Both platforms are highly capable. The Pixhawk 6C offers a simpler, fully integrated package that is easier to deploy for an initial prototype. The Cube Orange+ provides greater modularity at the cost of higher complexity and expense. For the current development phase the integrated Pixhawk solution is more practical.

**Matek H743-Wing V3 vs Cube Orange+**  
The Matek board emphasises compactness and fixed-wing integration; the Cube emphasises modularity and expandability. Neither matches the overall balance of redundancy, connectivity and development practicality offered by the Pixhawk 6C for this project stage.

## 6. Final Selection

**Selected flight controller:** Holybro Pixhawk 6C

The Pixhawk 6C is recommended as the flight controller for the initial development of the 5-metre glider.

### Reasons for selection

1. **Sensor redundancy** – Redundant IMUs improve robustness and allow better monitoring of sensor health.  
2. **Processing performance** – The STM32H743 provides ample capacity for ArduPlane and associated systems.  
3. **ArduPilot (and PX4) compatibility** – The board is fully supported by ArduPilot and also by PX4, preserving the option to revisit the second-ranked software platform if required.  
4. **Peripheral connectivity** – Clear interfaces for GPS, telemetry, airspeed, receivers and the four control-surface servos.  
5. **Development flexibility** – Mature ecosystem that supports future hardware and software expansion.  
6. **Practicality for the prototype** – More straightforward than the Cube Orange+ and more redundant than the Matek H743-Wing V3.

## 7. Development Considerations

Before installing the selected board in the aircraft the following items should be completed:

- Confirm the exact hardware revision and current ArduPilot firmware support  
- Verify all required input and output connections  
- Confirm servo power requirements and supply design  
- Verify GPS and airspeed sensor compatibility  
- Establish a reliable ground-station link  
- Validate manual override and failsafe behaviour  
- Test the complete configuration in simulation (including JSBSim where possible)  
- Perform a full hardware bench test  
- Conduct controlled low-altitude prototype flights

## 9. Conclusion

After comparing the Holybro Pixhawk 6C, Matek H743-Wing V3 and CubePilot Cube Orange+, the Holybro Pixhawk 6C is selected as the preferred flight controller for the glider.

Although the Matek board offers an attractive compact fixed-wing solution and the Cube Orange+ provides superior modularity, the Pixhawk 6C delivers the best overall combination of sensor redundancy, processing capability, peripheral connectivity and development practicality for the initial prototype. A further decisive factor is its strong compatibility with both of the project’s top-ranked software platforms (ArduPilot and PX4).

This combination provides a solid foundation for the low-altitude prototype phase and leaves clear paths for future experimental expansion.
