---
title: "Flight Control Software Evaluation and Selection"
date: 2026-11-16
author: matthew-zelenka
collaborators:
  - nitya-singh
timeCommitted: 4
hoursByMember:
  matthew-zelenka: 3
  nitya-singh: 3
contributions:
  matthew-zelenka: |+
    ## ArduPilot Research

    I investigated ArduPilot as a potential flight-control platform for our autonomous fixed-wing glider. Particular attention was given to its ArduPlane implementation, which provides support for conventional fixed-wing aircraft.

    I researched its existing flight-control capabilities, including aircraft stabilisation, autonomous navigation, flight modes, sensor integration and software-in-the-loop simulation. I also investigated its customisation capabilities, particularly Lua scripting and the possibility of modifying the underlying C++ source code.

    The investigation focused on whether ArduPilot could provide a suitable foundation for the project while still allowing additional functionality to be developed for the custom flight manoeuvre.

    ## PX4 Research

    I also investigated PX4 as an alternative flight-control platform. The main focus was its modular software architecture and how its individual components can be extended or replaced.

    I looked into its fixed-wing support, autonomous functionality, simulation capabilities and integration with other software systems, including ROS 2. Its architecture appeared particularly suitable for projects involving more extensive modifications to the underlying flight-control system.

    ## Evaluation Criteria and Software Selection

    Following the individual software investigations, I established a set of evaluation criteria based on the requirements of the glider project.

    I developed a weighted decision matrix to compare all six candidates, assigning importance to fixed-wing support, custom development, autonomous functionality, simulation, hardware compatibility, documentation, ease of development and extensibility.

    I then evaluated the candidates using a consistent scoring system and used the resulting weighted scores to inform the final software selection.

    ArduPilot was selected as the recommended initial platform due to its existing fixed-wing functionality, customisation capabilities and balance between development flexibility and implementation effort. PX4 was retained as a strong alternative.

  nitya-singh: |+
    ## Research into Alternative Flight Control Platforms

    I investigated several alternative open-source flight-control platforms to determine their suitability for the autonomous fixed-wing glider.

    The research covered INAV, Betaflight and Paparazzi UAV, focusing on their intended applications, fixed-wing support, autonomous capabilities, software architecture and suitability for experimental development.

    INAV was investigated as a navigation-oriented flight-control platform with support for fixed-wing aircraft. Its existing autonomous navigation functionality and relatively accessible configuration make it a potential option for conventional autonomous glider operation.

    Betaflight was also considered, although its primary focus on FPV racing and multirotor aircraft makes it less suitable for the project's fixed-wing requirements.

    Paparazzi UAV was investigated as a more research-oriented alternative. Its support for experimental unmanned aircraft and custom flight-control development makes it relevant to the project, although its smaller development ecosystem may introduce additional integration challenges.

    ## Custom Flight Controller Research

    I also considered the possibility of developing an entirely custom flight-control system rather than adapting an existing autopilot.

    This approach would provide complete control over the software architecture and allow control algorithms to be designed specifically around the glider and its intended manoeuvre.

    However, developing the fundamental flight-control functionality, sensor integration, state estimation, stabilisation and safety systems would require considerable additional development and testing.

    This option was therefore included in the comparison as a potential development approach, although it may be less practical for the initial prototype.
draft: false
---

# Flight Control Software Evaluation and Selection

**Project:** Autonomous Glider Development  
**Aircraft:** Unmanned Experimental Fixed-Wing Glider  
**Purpose:** Evaluation and selection of flight-control software

## 1. Project Overview

The objective of this project is to develop an unmanned fixed-wing glider capable of performing a custom flight manoeuvre.

The initial development is focusing on a low-altitude prototype. This will allow the aircraft's flight characteristics, control systems, sensors and software to be investigated and tested before considering more demanding operating conditions.

An important part of the project is selecting suitable flight-control software. The selected platform should provide the fundamental functionality required to operate a fixed-wing aircraft while allowing sufficient flexibility for experimental development.

The main requirements identified were:

- Support for fixed-wing aircraft.
- Autonomous flight capabilities.
- Customisable flight-control behaviour.
- Sensor integration and telemetry.
- Simulation and testing capabilities.
- Easy extensibility and software modification.
- Hardware compatibility.
- An established development community.
- A reliable foundation for future development.

Six potential approaches were considered:

- ArduPilot (ArduPlane).
- PX4.
- INAV.
- Betaflight.
- Paparazzi UAV.
- Developing a completely custom flight controller from scratch.

## 2. Software Candidate Evaluation

### 2.1 ArduPilot

**Main purpose:** Open-source autonomous flight-control platform.

ArduPilot is an established open-source autopilot supporting multiple aircraft configurations, including fixed-wing aircraft, multirotors and helicopters.

Its fixed-wing implementation, ArduPlane, provides autonomous navigation, stabilisation, flight modes and configurable control systems.

**Advantages:**

- Extensive fixed-wing aircraft support.
- Mature autonomous flight capabilities.
- Configurable flight modes.
- Lua scripting support.
- Ability to modify the underlying C++ source code.
- Extensive hardware compatibility.
- Large development community.
- Software-in-the-Loop (SITL) simulation support.
- Established documentation and development tools.

**Disadvantages:**

- Large and relatively complex codebase.
- Some advanced modifications require understanding its internal architecture.
- Configuration can be overwhelming for new developers.
- Custom behaviour may require working within existing software structures.

**Relevance to the project:**

ArduPilot provides a strong starting point because it already supports conventional fixed-wing aircraft. Its existing functionality reduces the amount of fundamental flight-control software that needs to be developed.

One particularly useful feature is its support for Lua scripting. This provides a way to introduce additional behaviour and extend existing functionality without necessarily modifying the entire underlying codebase.

For more substantial modifications, the C++ source code can also be changed or extended.

This makes ArduPilot particularly attractive because it provides both relatively accessible customisation and the possibility of deeper software development if required.

Its SITL capabilities could also be useful when integrating the flight controller with JSBSim for software-in-the-loop testing.

### 2.2 PX4

**Main purpose:** Modular open-source autonomous flight-control platform.

PX4 is an open-source flight-control platform designed for autonomous vehicles, including fixed-wing aircraft and multirotors.

It uses a modular architecture that allows individual components of the flight-control system to communicate through its internal messaging framework.

**Advantages:**

- Modular software architecture.
- Strong developer-oriented ecosystem.
- Fixed-wing aircraft support.
- Simulation through SITL and HITL.
- Integration with ROS 2.
- Extensive customisation possibilities.
- Suitable for research and experimental development.
- Individual software modules can be developed and modified.

**Disadvantages:**

- Can require substantial development knowledge.
- Custom functionality may require developing or modifying software modules.
- Architecture can be challenging for beginners.
- Configuration and integration may take considerable time.

**Relevance to the project:**

PX4 is particularly attractive if the project eventually requires substantial development of custom flight-control software.

Its modular architecture provides opportunities to develop new components and integrate them into the existing flight-control system without necessarily rewriting the entire platform.

PX4 is therefore a strong alternative to ArduPilot, particularly if the project develops towards a more extensively customised control architecture.

### 2.3 INAV

**Main purpose:** Navigation-oriented open-source flight-control firmware.

INAV is an open-source flight-control firmware designed for aircraft and multirotors, with particular emphasis on navigation and accessible autonomous flight functionality.

It supports fixed-wing aircraft and provides navigation features such as GPS-based position control and autonomous missions.

**Advantages:**

- Fixed-wing aircraft support.
- GPS-based navigation.
- Relatively accessible configuration.
- Open-source software.
- Suitable for smaller experimental aircraft.
- Established hobbyist community.

**Disadvantages:**

- Less extensive experimental development infrastructure than ArduPilot or PX4.
- More limited flexibility for complex custom software development.
- Smaller research-oriented ecosystem.
- Not primarily designed as a platform for developing entirely new control architectures.

**Relevance to the project:**

INAV could be suitable for a relatively straightforward autonomous fixed-wing glider.

However, the project's emphasis on custom manoeuvre development makes the additional software-development flexibility offered by ArduPilot and PX4 more attractive.

### 2.4 Betaflight

**Main purpose:** FPV and acrobatic flight-control firmware.

Betaflight is an open-source flight-control firmware primarily designed for FPV racing drones and acrobatic multirotors.

Its architecture emphasises responsive stabilisation and high-performance manual flight.

**Advantages:**

- Excellent stabilisation performance for its intended applications.
- Fast control response.
- Large hobbyist community.
- Extensive configuration options.
- Broad support for FPV hardware.

**Disadvantages:**

- Primarily designed for multirotors.
- Not intended as a comprehensive fixed-wing autonomous autopilot.
- Limited suitability for autonomous glider development.
- Less appropriate for experimental fixed-wing control systems.

**Relevance to the project:**

Betaflight is not a suitable primary candidate for this project. Its main design objectives do not align with the requirements of an autonomous fixed-wing glider.

It is therefore unlikely to provide a suitable foundation without substantial changes to its intended functionality.

### 2.5 Paparazzi UAV

**Main purpose:** Research-oriented open-source UAV autopilot.

Paparazzi UAV is an open-source autopilot platform developed with research, experimentation and autonomous aircraft operation in mind.

It supports different aircraft configurations and provides an environment for developing experimental UAV systems.

**Advantages:**

- Research-oriented architecture.
- Open-source development.
- Fixed-wing aircraft support.
- Customisable flight-control software.
- Simulation capabilities.
- Suitable for academic and experimental projects.

**Disadvantages:**

- Smaller user community than ArduPilot and PX4.
- Potentially steeper learning curve.
- Less extensive commercial hardware ecosystem.
- May require additional development effort for certain integrations.

**Relevance to the project:**

Paparazzi UAV is a strong candidate from a research perspective.

Its experimental focus and support for fixed-wing aircraft make it relevant to a project involving custom aircraft behaviour.

However, its smaller ecosystem may increase development and integration time compared with ArduPilot and PX4.

### 2.6 Custom Flight Control Software

**Main purpose:** Development of an entirely custom flight-control system.

Another possibility considered was developing the flight-control software entirely from scratch rather than using an existing autopilot.

This would involve developing the software responsible for processing sensor measurements, estimating the aircraft's state, calculating control responses and communicating with the aircraft's control systems.

**Advantages:**

- Complete control over the software architecture.
- Ability to design control algorithms specifically for the glider.
- No reliance on the architecture of an existing autopilot.
- Freedom to implement experimental control methods.
- Opportunity to develop a deeper understanding of flight-control systems.
- Software can be designed specifically around the project's requirements.

**Disadvantages:**

- Significant development time and complexity.
- Fundamental flight-control functionality would need to be implemented.
- Sensor integration and state estimation would need to be developed.
- Stabilisation and control functionality would require extensive validation.
- Greater testing and verification requirements.
- Increased development risk.

**Relevance to the project:**

Developing a completely custom flight controller would provide the greatest flexibility for experimenting with different control architectures and implementing the manoeuvre required by the project.

However, it would also significantly increase the amount of software development required.

A substantial amount of time would need to be spent implementing and validating fundamental flight-control functionality before focusing on the more experimental objectives of the capstone.

For this reason, developing an entirely custom flight controller is considered a possible long-term direction but is not recommended as the initial approach.

## 3. Weighted Decision Matrix

### 3.1 Purpose of the Evaluation

Following the investigation of the six candidates, a weighted decision matrix was developed to provide a more structured comparison.

Rather than selecting a platform based purely on general capabilities, each candidate was evaluated against criteria derived from the requirements of the glider project.

Each criterion was assigned a weighting based on its relative importance to the project.

The platforms were then scored from 1 to 5:

| Score | Description     |
|-------|-----------------|
| 1     | Very poor       |
| 2     | Below average   |
| 3     | Adequate        |
| 4     | Good            |
| 5     | Excellent       |

The weighted score for each criterion was calculated using:

$$S_i = W_i \times R_i$$

Where:

- \(S_i\) is the weighted score.
- \(W_i\) is the criterion weighting expressed as a decimal.
- \(R_i\) is the rating assigned to the software.

The final score was calculated by summing the weighted scores:

$$S_{\text{total}} = \sum_{i=1}^{n} W_i R_i$$

The maximum possible score is 5.

### 3.2 Evaluation Criteria and Weightings

The following criteria were selected based on the project's technical requirements.

| Evaluation criterion          | Weight | Reason for inclusion |
|-------------------------------|--------|----------------------|
| Fixed-wing support            | 20%    | The platform must support the glider's aircraft configuration. |
| Custom software development   | 15%    | The project requires the possibility of implementing experimental functionality. |
| Autonomous capabilities       | 10%    | Existing autonomous flight functionality reduces development effort. |
| Simulation and testing        | 10%    | Simulation is important for testing software before physical implementation. |
| Hardware compatibility        | 10%    | The platform must support suitable flight-controller hardware and peripherals. |
| Documentation and community   | 10%    | Good documentation and community support reduce development difficulties. |
| Ease of development           | 5%     | Initial setup and development complexity affect project progress. |
| Research suitability          | 5%     | The platform should be appropriate for experimental development. |
| Ease of extensibility         | 15%    | It should be possible to add functionality without unnecessarily rewriting the existing system. |
| **Total**                     | **100%** | |

Fixed-wing support was given the highest weighting because the project specifically involves a fixed-wing glider.

Custom software development and ease of extensibility were also assigned significant weightings. These are important because the project involves implementing a custom manoeuvre rather than simply operating a conventional autonomous aircraft.

Ease of extensibility was considered separately from general custom software development. A platform might allow extensive source-code modifications but still make relatively small changes difficult to implement.

For example, ArduPilot supports Lua scripting, which provides an additional mechanism for extending existing functionality without necessarily modifying its underlying C++ code.

### 3.3 Weighted Comparison Matrix

The following table contains the preliminary evaluation scores for all six candidates.

| Evaluation criterion          | Weight | ArduPilot | PX4 | INAV | Betaflight | Paparazzi | Custom |
|-------------------------------|--------|-----------|-----|------|------------|-----------|--------|
| Fixed-wing support            | 20%    | 5         | 5   | 4    | 1          | 5         | 3      |
| Custom development            | 15%    | 5         | 5   | 3    | 2          | 5         | 5      |
| Autonomous capabilities       | 10%    | 5         | 5   | 4    | 2          | 5         | 1      |
| Simulation and testing        | 10%    | 5         | 5   | 3    | 3          | 4         | 2      |
| Hardware compatibility        | 10%    | 5         | 5   | 4    | 5          | 3         | 3      |
| Documentation and community   | 10%    | 5         | 5   | 4    | 5          | 3         | 1      |
| Ease of development           | 5%     | 4         | 3   | 4    | 4          | 3         | 1      |
| Research suitability          | 5%     | 4         | 5   | 3    | 2          | 5         | 5      |
| Ease of extensibility         | 15%    | 5         | 5   | 3    | 2          | 4         | 5      |
| **Weighted total (/5)**       | **100%** | **4.90**  | **4.90** | **3.55** | **2.45**   | **4.30**  | **2.95** |

**Note:** These scores represent preliminary qualitative engineering assessments based on the research conducted. They are not measured performance benchmarks. Actual capabilities depend on software versions, hardware configurations and implementation. In particular, the custom software scores assume development begins without an existing flight-control framework.

### 3.4 Comparison Results

The weighted results can be summarised as follows:

| Software          | Weighted score |
|-------------------|----------------|
| ArduPilot         | 4.90           |
| PX4               | 4.90           |
| Paparazzi UAV     | 4.30           |
| INAV              | 3.55           |
| Custom software   | 2.95           |
| Betaflight        | 2.45           |

The results show that ArduPilot and PX4 are the strongest candidates, achieving equal weighted scores of 4.90.

Paparazzi UAV also performed well due to its research-oriented design and customisation capabilities.

INAV provides a reasonable solution for conventional autonomous fixed-wing applications, but offers less flexibility for the project's experimental requirements.

Developing custom software scored relatively poorly overall despite its high potential for customisation. This is primarily due to the amount of fundamental functionality that would need to be developed and validated.

Betaflight received the lowest score because its primary design objectives do not align with the requirements of the project.

## 4. Comparison of the Leading Candidates

### ArduPilot vs PX4

These are the two strongest candidates identified by the weighted evaluation.

ArduPilot provides an established fixed-wing autopilot with a wide range of existing functionality. It allows developers to build upon an existing system rather than developing fundamental flight-control functionality independently.

One particularly useful feature is its Lua scripting support. This allows certain additional behaviours to be implemented through scripts, providing a relatively accessible way of extending the system.

For more substantial changes, its C++ source code can also be modified.

PX4 provides a modular architecture that is particularly attractive for developers who want to create new software components and experiment with different control-system designs.

Both platforms provide extensive simulation capabilities and support for fixed-wing aircraft.

The main distinction is that ArduPilot provides a mature, feature-rich autopilot with several mechanisms for extending existing functionality, whereas PX4 offers a particularly modular development architecture.

## 5. Final Software Selection

**Selected platform:** ArduPilot / ArduPlane

Following the evaluation, ArduPilot was selected as the recommended flight-control platform for the initial development of the project.

Although PX4 achieved an equal weighted score, ArduPilot was selected based on its combination of existing fixed-wing functionality, customisation capabilities and development practicality.

### Reasons for Selection

**1. Strong fixed-wing support**  
ArduPlane is specifically designed for fixed-wing aircraft. This provides a suitable foundation for the glider without requiring the development of an entirely new autopilot.

**2. Existing autonomous functionality**  
The platform already provides flight stabilisation, navigation, sensor integration and autonomous mission functionality.  
This allows development efforts to focus on the aircraft and its experimental requirements.

**3. Ease of extensibility**  
ArduPilot provides several ways to extend its functionality.  
Lua scripting allows additional behaviour to be introduced without necessarily modifying the underlying autopilot code.  
For more substantial modifications, the C++ source code is also available.  
This provides a useful balance between relatively accessible customisation and deeper software development.

**4. Simulation capabilities**  
Software-in-the-Loop simulation allows the aircraft and software to be tested in a virtual environment.  
This is particularly valuable when evaluating new functionality before conducting physical flight tests.

**5. Hardware compatibility**  
ArduPilot supports a broad range of flight controllers and peripheral hardware.  
This provides flexibility when selecting the electronics for the prototype.

**6. Development ecosystem**  
Its large community, documentation and established development ecosystem make troubleshooting and integration easier.

### Why PX4 Was Not Selected as the Winner

PX4 was effectively tied with ArduPilot in the weighted evaluation.

If the project were primarily focused on developing an entirely new flight-control architecture, PX4 could be the better choice.

However, the initial project requires a functional fixed-wing autopilot that can be progressively customised.

ArduPilot provides a particularly strong balance between existing functionality, extensibility and development effort.

PX4 will therefore remain the preferred alternative if future development requires more substantial changes to the underlying flight-control architecture.

### Why Custom Software Was Not Selected

Although developing a completely custom flight controller would provide the greatest architectural freedom, it would significantly increase development time and complexity.

The project would need to implement and validate fundamental functionality before focusing on the custom manoeuvre.

Using ArduPilot allows existing functionality to be utilised while retaining the possibility of extending or modifying the software as required.

## 6. Conclusion

After evaluating six potential flight-control approaches, ArduPilot was selected as the recommended platform for the unmanned experimental glider.

The weighted evaluation identified ArduPilot and PX4 as the strongest candidates, with both achieving a score of 4.90 out of 5.

Although PX4 offers an attractive modular architecture, ArduPilot provides a particularly practical combination of existing fixed-wing functionality, autonomous capabilities, hardware compatibility and extensibility.

Its Lua scripting support is especially relevant because it provides a relatively accessible method of introducing additional functionality, while its underlying C++ code can still be modified if more substantial changes are required.

Paparazzi UAV also provides strong research capabilities, while INAV offers a simpler alternative for conventional autonomous fixed-wing applications. Betaflight was considered less suitable due to its primary focus on multirotor aircraft.

Developing a completely custom flight controller remains a possible future direction but would introduce considerable additional development and verification requirements.

**Final decision:** ArduPilot (ArduPlane).

PX4 remains the preferred alternative if future development shifts towards a more extensively customised flight-control architecture.

The next stage will involve setting up ArduPilot, investigating its internal architecture and exploring how it can communicate with JSBSim for software-in-the-loop testing.
