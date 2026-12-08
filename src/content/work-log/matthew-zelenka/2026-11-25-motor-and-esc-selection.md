---
title: "Prototype Propulsion Sizing and Motor and ESC Selection"
date: 2026-11-25
author: matthew-zelenka
collaborators: []
timeCommitted: 4
hoursByMember:
  matthew-zelenka: 4
contributions:
  matthew-zelenka: |+
    ## Propulsion Sizing and Component Research

    I investigated the propulsion requirements for low-altitude testing of the glider prototype. I developed a parameter-based Python script (motor_calc.py) to calculate flight speed, aerodynamic drag, required lift, thrust and motor power for a specified aircraft geometry and climb rate.

    I used the simulated E387 airfoil data to estimate wing drag and calculated fuselage drag separately. I then researched a suitable brushless motor and sized the ESC using the motor's published maximum current rather than the estimated current from the script.

    The motor and ESC were identified as preliminary candidates. Propeller selection, battery sizing and physical verification remain future tasks.
draft: false
---

**Purpose:** Preliminary propulsion sizing for prototype flight testing  
**Motor candidate:** [PROPDRIVE v2 2836 1800KV](https://hobbyking.com/propdrive-v2-2836-1800kv-brushless-outrunner-motor.html)  
**ESC candidate:** [DYS 40 A SBEC](https://www.dys.hk/upload/2024-04-12/Fix-wing-ESC-Manual.pdf)

## 1. Introduction

The final prototype configuration is intended to be an unpowered glider following release from a balloon. A temporary propulsion system is proposed for initial low-altitude testing so that repeated flight tests can be conducted without a balloon launch. The motor and ESC are intended only for this testing configuration.

## 2. Calculation Approach and Python Script

I developed `motor_calc.py` to automate preliminary sizing. Aircraft geometry, mass, atmospheric conditions, aerodynamic coefficients, climb rate, efficiencies and design factors are defined as adjustable inputs. This allows the calculations to be repeated when the design changes without manually recalculating each result.

The script also contains preliminary electrical and battery estimates for internal analysis. These are not used as the basis for the ESC selection in this log, and battery selection is deferred.

### 2.1 Design Inputs

| Parameter | Value |
|---|---:|
| Wingspan | 3.0 m |
| Aspect ratio | 10 |
| Mean chord | 0.30 m |
| Total mass (including payload) | 3.0 kg |
| Payload mass | 1.5 kg |
| Reynolds number | 150,000 |
| Sea-level air density | 1.225 kg/m³ |
| Kinematic viscosity | 1.4607 × 10⁻⁵ m²/s |
| Climb rate | 3.0 m/s |
| Wing drag coefficient | 0.209579 |
| Fuselage length | 1.38 m |
| Fuselage diameter | 0.15 m |
| Assumed fuselage drag coefficient | 0.42 |
| Assumed propeller efficiency | 0.65 |
| Assumed motor efficiency | 0.85 |
| Motor power design factor | 1.75 |
| ESC current design factor | 1.25 |

## 3. Aerodynamic Calculations

### 3.1 Wing Geometry and Flight Speed

Using the [wing geometry relationship](https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/wing-geometry/):

<p>S = b<sup>2</sup>/AR = 3<sup>2</sup>/10 = 0.900 m<sup>2</sup></p>

The [Reynolds number equation](https://www.grc.nasa.gov/www/k-12/airplane/reynolds.html) was rearranged to calculate the flight speed:

<p>V = Reν/c = 150000(1.4607 × 10<sup>−5</sup>)/0.30 = 7.3035 m/s</p>

Using the [dynamic pressure equation](https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/dynamic-pressure/):

<p>q = ½ρV<sup>2</sup> = ½(1.225)(7.3035)<sup>2</sup> ≈ 32.671 Pa</p>

### 3.2 Wing and Fuselage Drag

The simulated E387 airfoil data at Reynolds number 150,000 were used to select the drag coefficient. Other project simulations suggest stall near 17°, so the coefficient at 17° was used as a high-drag sizing assumption. The E387 table itself shows peak lift at 12°, not 17°.

Using the [aerodynamic drag equation](https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/drag-equation/):

<p>D<sub>wing</sub> = qSC<sub>D</sub> = 32.671(0.900)(0.209579) ≈ 6.163 N</p>

The fuselage frontal area was approximated as a circular cross-section:

<p>A<sub>fus</sub> = πd<sup>2</sup>/4 = π(0.15)<sup>2</sup>/4 ≈ 0.01767 m<sup>2</sup></p>

<p>D<sub>fus</sub> = qA<sub>fus</sub>C<sub>D,fus</sub> ≈ 0.242 N</p>

<p>D<sub>total</sub> = D<sub>wing</sub> + D<sub>fus</sub> = 6.405 N</p>

### 3.3 Climb Performance and Required Lift

Using the steady-climb force balance described in [MIT Unified Engineering aircraft performance materials](https://web.mit.edu/16.unified/www/archives%202007-2008/), assuming thrust acts along the flight path:

<p>γ = sin<sup>−1</sup>(V<sub>climb</sub>/V) = sin<sup>−1</sup>(3/7.3035) ≈ 24.253°</p>

<p>W = mg = 3(9.80665) ≈ 29.420 N</p>

<p>L = W cos(γ) ≈ 26.823 N</p>

Rearranging the [lift equation](https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/lift-equation/):

<p>C<sub>L,req</sub> = L/(qS) ≈ 0.912</p>

The required lift coefficient and the selected high-drag coefficient are independent sizing estimates, not a matched operating point on the airfoil polar.

## 4. Thrust and Motor Power Requirements

Using the [steady-climb force balance](https://web.mit.edu/16.unified/www/archives%202007-2008/):

<p>T = D<sub>total</sub> + W sin(γ) ≈ 18.490 N</p>

<p>T/W ≈ 0.628</p>

Useful power is force multiplied by flight speed. Shaft and electrical power were estimated using the assumed efficiencies:

<p>P<sub>useful</sub> = TV ≈ 135.039 W</p>

<p>P<sub>shaft</sub> = P<sub>useful</sub>/η<sub>prop</sub> ≈ 207.752 W</p>

<p>P<sub>motor</sub> = P<sub>shaft</sub>/η<sub>motor</sub> ≈ 244.414 W</p>

A design factor of 1.75 was applied to allow for uncertainty in the aerodynamic and propulsion estimates:

<p>P<sub>shaft,target</sub> = 1.75P<sub>shaft</sub> = 363.566 W</p>

<p>P<sub>electrical,target</sub> = 1.75P<sub>motor</sub> = 427.725 W</p>

### 4.1 Calculation Results

| Parameter | Script result |
|---|---:|
| Wing area | 0.900 m² |
| Flight speed | 7.303 m/s |
| Dynamic pressure | 32.671 Pa |
| Aircraft weight | 29.420 N |
| Wing loading | 32.689 N/m² |
| Climb angle | 24.253° |
| Wing drag | 6.163 N |
| Fuselage drag | 0.242 N |
| Total drag | 6.405 N |
| Required lift | 26.823 N |
| Required lift coefficient | 0.912 |
| Required thrust | 18.490 N |
| Thrust-to-weight ratio | 0.628 |
| Useful power | 135.039 W |
| Shaft power | 207.752 W |
| Motor electrical power | 244.414 W |
| Motor shaft power target | 363.566 W |

## 5. Motor Selection

The [PROPDRIVE v2 2836 1800KV brushless outrunner motor](https://hobbyking.com/propdrive-v2-2836-1800kv-brushless-outrunner-motor.html) was identified as a preliminary candidate. The product specifications recorded in the motor selection report are listed below.

| Parameter | Specification |
|---|---|
| Motor type | Brushless outrunner |
| Velocity constant | 1800 RPM/V |
| Maximum power | 438 W at 15 V |
| Maximum current | 30 A |
| Supported supply | 3S–4S LiPo |
| Recommended ESC | 40–50 A |
| Pole count | 12 |
| Shaft diameter | 3.175 mm |
| Motor diameter | 28 mm |
| Connectors | 3.5 mm bullet |
| Mass | 82 g |

The published maximum power exceeds the estimated operating electrical power of 244.414 W and the electrical design target of 427.725 W. Assuming 85% efficiency and treating the published rating as electrical input, the estimated shaft power is 372.3 W, corresponding to a design margin of approximately 1.79, which exceeds the selected design factor of 1.75. The continuous power rating and thrust capability remain unverified. No propeller has been selected.

## 6. ESC Selection

The ESC was sized using the motor's [published maximum current](https://hobbyking.com/propdrive-v2-2836-1800kv-brushless-outrunner-motor.html) of 30 A and an assumed current design factor of 1.25:

<p>I<sub>ESC,req</sub> = SF<sub>ESC</sub>I<sub>motor,max</sub> = 1.25(30) = 37.5 A</p>

The [DYS 40 A SBEC fixed-wing ESC](https://www.dys.hk/upload/2024-04-12/Fix-wing-ESC-Manual.pdf) was identified as a candidate because its continuous current rating exceeds 37.5 A and its supported voltage range covers that of the motor.

| Parameter | Specification |
|---|---|
| Continuous current | 40 A |
| Burst current | 50 A |
| Supported supply | 2S–6S LiPo |
| BEC type | Switching |
| BEC output | 5 V, 4 A |
| Dimensions | 52 × 25 × 11 mm |
| Mass | 43 g |

The BEC specification is listed for completeness. It is not assumed to power the servos. The exact ESC variant must be confirmed.

## 7. Conclusion and Next Steps

The Python script provides a repeatable preliminary sizing method. The motor and ESC have been identified as candidates for the powered testing configuration, and the motor meets the preliminary design margin under the assumed motor efficiency. The drag model does not explicitly include finite-wing induced drag, tail drag or interference drag, and the fuselage coefficient and efficiencies are assumptions. Future work includes verifying the aerodynamic inputs, selecting a propeller, confirming component ratings and evaluating thrust, current and thermal performance. Battery sizing will be completed separately.
