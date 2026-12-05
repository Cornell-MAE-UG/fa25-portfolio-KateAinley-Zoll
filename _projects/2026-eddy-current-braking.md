---
layout: project
title: Eddy Current Braking System
description: MAE 3260 - System Dynamics and Control
technologies: [PID Control, Transfer Functions, System Modeling]
image: assets/images/eddy-current-braking/system.png
---

<style>
.eddy-figure { width: 100%; max-width: 100%; height: auto !important; max-height: none !important; object-fit: contain !important; display: block; margin: 1rem auto; }
</style>

**Topic of Interest:** CUAir Airdrop System

[Download the original full report (PDF)]({{ "/assets/images/eddy-current-braking/report.pdf" | relative_url }})

**Abstract:** The CUAir project team has a controlled airdrop mission with a goal to slow down a payload to a specific speed before landing on its target. The payload weight (up to 3 lbs) is unknown until competition, so an adaptive braking system that uses electromagnetic brakes would be necessary. The system needs to use a PID controller to compensate for the rotation rate error as it approaches landing. We decided to study this project because it achieves a relevant mission goal which has struggled in the past. We plan to study whether this system is feasible for a payload of this size, and also how to implement the controls.

## Individual Contributions

| Student | Task / Role |
| --- | --- |
| Andrea Wang | Compared PID and non-PID controllers to evaluate differences and benefits. |
| Allison Newman | Incorporated boundary conditions and success criteria to calculate PID gains. |
| Camille Eckert | Created the system block diagram and feedback loop. |
| **Kate Ainley-Zoll** | Utilized the block diagram to derive the transfer function relating rotational speed to payload speed. |

## List of MAE 3260 concepts or skills used in this group work:
-   Block Diagrams

-   Steady-State Behavior

-   Feedback Control Law

-   Transfer Functions

## Introduction:
The Cornell Unmanned Air System Project Team (CUAir) is required to complete an airdrop mission: dropping an unknown mass during flight and having it slowly land close to a target \[1\]. The mass and environmental factors are unknown before competition, so the team is looking to create an Eddy Current Braking System to continuously adapt to the payload system and use electromagnetic brakes to apply a force to the payload.

An Eddy Current is a closed loop of electrical current induced inside a conductor when it experiences a changing magnetic field or moves relative to a magnetic field \[2\]. While most aircraft know the mass of their payload beforehand, a variable current system can benefit the precision, accuracy, and versatility of the system but requires significantly more power than hook-and-latch or servo-based release systems \[3\].

![Report figure]({{ "/assets/images/eddy-current-braking/payload-distribution.png" | relative_url }}){: .eddy-figure }
>
Figure 1: Possible payload weight distribution

## Block Diagram
Since the inputs given before competition are the required landing speed and drop height, we worked from there to continuously check the output speed. Our block diagram shows a PID controller that goes to a current limiter to preserve the power of the aircraft. Once the control math is completed, the payload mass will be inputted, and the resulting speed will be compared to our requirement, creating a closed-loop system as shown below.

![Report figure]({{ "/assets/images/eddy-current-braking/system.png" | relative_url }}){: .eddy-figure }

Figure 2: Proposed physical system with actively controlled electromagnet and rotational speed feedback

![Report figure]({{ "/assets/images/eddy-current-braking/block-diagram.jpg" | relative_url }}){: .eddy-figure }

Figure 3: Completed Block Diagram

## Transfer Function
Our initial equations are the translational equation of motion for the payload and the rotational equation of motion for the spool.

$$
mg - T = m\ddot{x}
$$

$$
Tr - \tau_{b} = J\dot{\omega}
$$

Kinematic constraints:

$$
\dot{x} = r\omega
$$

$$
\ddot{x} = r\dot{\omega}
$$

Our resulting equation:

$$
(J + mr^{2})\alpha = mgr - \tau_{b}
$$

Where $J + mr^{2}$ is the equivalent rotational inertia accounting for the payload mass located at a distance r from the center of the spool. Using Ampere's Law, Faraday's Law of Induction, Ohm's Law, and the Lorentz Force Law learned from PHYS 2213, we established a table of term definitions to translate from the physical motion of the payload and spool to the electromagnetic current driving said motion.

| Variable | Definition | Units |
| --- | --- | --- |
| $k_g$ | Geometry correction factor | Dimensionless |
| $\sigma$ | Electrical conductivity | S/m |
| $V$ | Effective conductor volume | m³ |
| $R$ | Effective braking radius | m |
| $\mu_0$ | Permeability of free space | H/m |
| $N$ | Number of coil turns | Dimensionless |
| $l_g$ | Total magnetic air-gap length | m |
| $K_b$ | Electromagnetic braking constant | N·m·s/A² |
| $I$ | Electromagnet current | A |
| $\omega$ | Angular velocity | rad/s |

$$
K_{b} = k_{g}\sigma VR^{2}\left( \frac{\mu_{0}N}{l_{g}} \right)^{2}
$$

Define $\tau_{b} = K_{b}I^{2}\omega$

$J_{eq}\alpha + K_{b}I^{2}\omega = mgr$ (8)

To create a transfer function, we linearized equation 8 with the Taylor Series Expansion:

$$
J_{eq}\delta\alpha + A\delta\omega = - C\delta I
$$

$$
I_{0} = \sqrt{\frac{mgr/\omega_0-b}{K_b}}
$$

$$
A = b + K_{b}I_{0}^{2}
$$

$$
C = 2K_{b}I_{0}\omega_{0}
$$

| Variable | Definition | Units |
| --- | --- | --- |
| $\delta$ | Small perturbation around equilibrium operating point ($I_0$) | m |
| $\omega_0$ | Steady-state rotation rate | m/s |

We then created the PID feedback loop and incorporated the control law:

$$
e(t) = \omega(t) - \omega_{ref}(t)
$$

$$
I(t) = K_{p}e(t) + K_{i}\int_{0}^{t}e(\lambda)d\lambda + K_{d}\frac{de}{dt}
$$

To calculate gains, we took the Laplace transform of the control law, assuming zero initial perturbations:

$$
\Delta I(s) = K_{p}\Delta E(s) + \frac{K_{i}}{s}\Delta E(s) + K_{d}s\Delta E(s)
$$

When factoring out the error we get:

$$
\Delta I(s) = \left( K_{p} + \frac{K_{i}}{s} + K_{d}s \right)\Delta E(s)
$$

$$
G_{c}(s) = \frac{\Delta I(s)}{\Delta E(s)} = \frac{K_{d}s^{2} + K_{p}s + K_{i}}{s}
$$

$$
\Delta I(s) = \left( K_{p} + \frac{K_{i}}{s} + K_{d}s \right)\lbrack\Delta\Omega(s) - \Delta\Omega_{ref}(s)\rbrack
$$

The closed-loop transfer function helps us to understand how the entire braking system behaves once the PID controller is implemented rather than just on its own.

$$
J_{eq}\delta\dot{\omega} + A\delta\omega = - C\delta I
$$

Take the Laplace transform:

$$
J_{eq}s\Delta\Omega(s) + A\Delta\Omega(s) = - C\Delta I(s)
$$

$$
(J_{eq}s + A)\Delta\Omega(s) = - C\Delta I(s)
$$

Substituting our transformed control law into the equation:

$$
(J_{eq}s + A)\Delta\Omega(s) = - C\frac{K_{d}s^{2} + K_{p}s + K_{i}}{s}\lbrack\Delta\Omega(s) - \Delta\Omega_{ref}(s)\rbrack
$$

Multiply both sides by s and distribute/collect the angular velocity terms:

$$
\lbrack J_{eq}s^{2} + As + C(K_{d}s^{2} + K_{p}s + K_{i})\rbrack\Delta\Omega(s) = C(K_{d}s^{2} + K_{p}s + K_{i})\Delta\Omega_{ref}(s)
$$

$$
\lbrack(J_{eq} + CK_{d})s^{2} + (A + CK_{p})s + CK_{i}\rbrack\Delta\Omega(s) = C(K_{d}s^{2} + K_{p}s + K_{i})\Delta\Omega_{ref}(s)
$$

$$
\frac{\Delta\Omega(s)}{\Delta\Omega_{ref}(s)} = \frac{CK_{d}s^{2} + CK_{p}s + CK_{i}}{(J_{eq} + CK_{d})s^{2} + (A + CK_{p})s + CK_{i}} = \ T(s)
$$

Using the gain block defined previously, we can relate the rotational velocity of the conductive object to the translational velocity of the payload using our previously defined of constraint:

$$
v(t) = r\omega(t)
$$

Laplace Transform:

$$
\Delta V(s) = r\Delta\Omega(s)
$$

$$
G_{v}(s) = \frac{\Delta V(s)}{\Delta\Omega(s)} = r
$$

$$
G_{total}(s) = \frac{\Delta V(s)}{\Delta\Omega(s)}\frac{\Delta\Omega(s)}{\Delta\Omega_{ref}(s)}
$$

$$
G_{total}(s) = r\left( \frac{CK_{d}s^{2} + CK_{p}s + CK_{i}}{(J_{eq} + CK_{d})s^{2} + (A + CK_{p})s + CK_{i}} \right)
$$

$$
\frac{\Delta V(s)}{\Delta\Omega_{ref}(s)} = \frac{rC(K_{d}s^{2} + K_{p}s + K_{i})}{(J_{eq} + CK_{d})s^{2} + (A + CK_{p})s + CK_{i}}
$$

## PID Math: Calculating Gains
Take Laplace Transform of control law:

$\Delta I(s) = \left( K_{p} + \frac{K_{i}}{s} + K_{d}s \right)E(s)$ so the controller TF is $D(s) = \frac{\Delta I(s)}{E(s)} = \left( K_{p} + \frac{K_{i}}{s} + K_{d}s \right)$

Closed-loop transfer function:

$$
T(s) = \frac{C(K_{d}s^{2} + K_{p}s + K_{i})}{(J_{eq} + CK_{d})s^{2} + (A + CK_{p})s + CK_{i}}
$$

where $K_d$ is the gain associated with derivative control, K~p~ is the gain associated with proportional control, and K~i~ is the gain associated with integral control.

The goal is to choose $K_d$, K~p~, and K~i~ so the poles of the TF are far enough on the left half of the s-plane such that the system response is fast and stable with minimal oscillations.

Characteristic equation:

$$
(J_{eq} + CK_{d})s^{2} + (A + CK_{p})s + CK_{i} = 0
$$

matching this to the typical second-order characteristic equation:

$s^{2} + 2\zeta\omega_{n}s + \omega_{n}^{2} = 0$.

The resulting equations are:

$\frac{A + CK_{p}}{J_{eq} + CK_{d}} = 2\varsigma\omega_{n}$ and $\frac{CK_{i}}{J_{eq} + CK_{d}} = \omega_{n}^{2}$

There are 3 unknowns and two equations, so set $K_d$ to 0 for now and simulate later. As a result,

$K_{p} = \frac{2\zeta\omega_{n}J_{eq} - A}{C}$ and $K_{i} = \frac{\omega_{n}^{2}J_{eq}}{C}$.

Now determine damping ratio and natural frequency;

Use the maximum allowable overshoot $M_p$ to help solve for damping ratio:

$$
\zeta = \frac{-\ln(M_p)}{\sqrt{\pi^2+\ln^2(M_p)}}
$$

Setting $M_p$=1.5% as a starting point, the damping ratio becomes 0.8.

Use settling time to solve for natural frequency:

$$
\omega_{n} = \frac{4}{\zeta t_{s}}
$$

The settling time is related to the drop height h where we want x($t_s$)\<h and:

$x(t) = r\int_{0}^{t}\omega(\lambda)d\lambda$.

Choose a time that allows the controller to settle before the payload reaches the ground. Our success criterion is for the payload to reach the group at a velocity of $ẋ \leq 3\ m/s$ and land within a $50\ ft\ (15.24\ m)$ radius of the target.

However, going back to the initial reason for implementing this controller, we don't know what the mass is until the competition starts nor the environmental factors such as wind speed. To calculate the range of gains ahead of time, we should follow this procedure:

1.  Calculate the gains for a nominal payload mass.

2.  Keep those gains constant.

3.  Simulate the nonlinear system across the entire payload mass range.

4.  Record the landing speed error for each mass.

5.  Adjust the gains to minimize the worst-case landing speed error while respecting current limits.

## Comparison to other systems
Using the passive braking system, payloads with weight $W \leq 1.58\ lbs\ $meet the drop speed requirement. Payloads with $W \geq 0.9\ lbs\ $meet the drop radius requirement. This aligns with physical expectations for this system: if the passive magnet is tuned to 1.58 lbs, all weights below this value will drop slower; however, the longer drop time of lighter payloads makes them more susceptible to wind drift and failure to meet the drop radius requirement. The expected wind velocity is $v_{wind} = 1\ m/s$, uniform across the drop distance. The drag against the wind velocity is calculated from the 11 x 9 in. face of the airdrop bounding box with $C_{d} = 1.05$. The range of weights that satisfy both requirements is $0.9 \leq W \leq 1.58\ lbs$, which is 45% of the possible weight distribution.

![Report figure]({{ "/assets/images/eddy-current-braking/passive.png" | relative_url }}){: .eddy-figure }

Figures 4, 5, and 6: Performance Graphs of Passive Braking System

Using the PID controller, all payloads meet the drop speed requirement, and payloads with $W \geq 0.11\ lbs$ meet the drop radius requirement. Nearly all payloads (99.9%) meet both requirements.

![Report figure]({{ "/assets/images/eddy-current-braking/pid.png" | relative_url }}){: .eddy-figure }

Figures 7, 8, and 9: Performance Graphs of PID Controller System

The system response of the PID controller with respect to time was also simulated:

![Report figure]({{ "/assets/images/eddy-current-braking/response.png" | relative_url }}){: .eddy-figure }

Figures 10 and 11: System Response of PID Controller System

At the max weight of 3 lbs, the coil must be able to supply a current of 0.6A, which is well within

what a commonly used 5 V source can deliver (as long as the total coil resistance stays below roughly 8 Ω)

## Conclusion
The PID controller is a clear improvement over the passive braking system, increasing the number of passable payload weights by over 2x. This large performance margin justifies the costs of implementing a more complex PID controller (e.g. requiring electrical integration and additional parts such as sensors). Through our work on this project, the CUAir team will be able to begin R&D on the drop system and verify our math and design.

## References
\[1\] "Competitions," *Student Unmanned Aerial Systems (SUAS)*. \[Online\]. Available: <https://suas-competition.org/competitions>

\[2\] "Understanding Eddy Currents: What They Are and Why They Matter," *Permag*, Apr. 8, 2026. \[Online\]. Available: <https://www.permag.com/understanding-eddy-currents-what-they-are-and-why-they-matter/>

\[3\] O. Keijzers, "How Does a Drone Payload Release Mechanism Work?," *Acecore Technologies*, Apr. 9, 2026. \[Online\]. Available: <https://acecoretechnologies.com/how-does-a-drone-payload-release-mechanism-work/>
