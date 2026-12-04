<script>
window.MathJax = {tex: {inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']]}, options: {skipHtmlTags: ['script', 'noscript', 'style', 'textarea', 'pre', 'code']}};
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>
<style>
.report-equation { text-align: center; overflow-x: auto; margin: 0.8em 0; }
</style>

**MAE 3260 Final Group Work: Exploring a System of Interest**

 **Eddy Current Braking System Report**  
**Topic of Interest:** CUAir Airdrop System

**Abstract:** The CUAir project team has a controlled airdrop mission with a goal to slow down a payload to a specific speed before landing on its target. The payload weight (up to 3 lbs) is unknown until competition, so an adaptive braking system that uses electromagnetic brakes would be necessary. The system needs to use a PID controller to compensate for the rotation rate error as it approaches landing. We decided to study this project because it achieves a relevant mission goal which has struggled in the past. We plan to study whether this system is feasible for a payload of this size, and also how to implement the controls. 

1-3 sentence summary of student’s work and  
key take-aways

| Student  | Task/Role | Portfolio |
| :---- | :---- | :---- |
| **Andrea Wang** | Compared the PID controller with a non-PID controller to evaluate the differences and benefits of the systems. | [https\://cornell-mae-ug.github.io/fa25-portfolio-andreaw868/projects/2026-eddy-current-braking/](https://cornell-mae-ug.github.io/fa25-portfolio-andreaw868/projects/2026-eddy-current-braking/)  |
| **Allison Newman** | Incorporated the boundary conditions and success criteria to work out the math for the PID controller. | [https\://cornell-mae-ug.github.io/fa25-portfolio-allisonkn/projects/2026-eddy-current-braking/](https://cornell-mae-ug.github.io/fa25-portfolio-allisonkn/projects/2026-eddy-current-braking/)  |
| **Camille Eckert** | Created the system block diagram, noting how the feedback loop is created. |  |
| **Kate Ainley-Zoll** | Utilized the block diagram to develop a transfer function that works from the rotational speed of the conductive object to the final speed of the payload. |  |

**List of MAE 3260 concepts or skills used in this group work:** 

* Block Diagrams  
* Steady-State Behavior  
* Feedback Control Law  
* Transfer Functions

**Introduction:**  
The Cornell Unmanned Air System Project Team (CUAir) is required to complete an airdrop mission: dropping an unknown mass during flight and having it slowly land close to a target \[1\]. The mass and environmental factors are unknown before competition, so the team is looking to create an Eddy Current Braking System to continuously adapt to the payload system and use electromagnetic brakes to apply a force to the payload.

An Eddy Current is a closed loop of electrical current induced inside a conductor when it experiences a changing magnetic field or moves relative to a magnetic field \[2\]. While most aircraft know the mass of their payload beforehand, a variable current system can benefit the precision, accuracy, and versatility of the system but requires significantly more power than hook-and-latch or servo-based release systems \[3\]. 

![Report figure 1](./report-images/image1.png)  
Figure 1: Possible payload weight distribution

**Block Diagram**  
Since the inputs given before competition are the required landing speed and drop height, we worked from there to continuously check the output speed. Our block diagram shows a PID controller that goes to a current limiter to preserve the power of the aircraft. Once the control math is completed, the payload mass will be inputted, and the resulting speed will be compared to our requirement, creating a closed-loop system as shown below.

![Report figure 2](./report-images/image2.png)  
Figure 2: Proposed physical system with actively controlled electromagnet and rotational speed feedback  
![Report figure 3](./report-images/image3.png)  
Figure 3: Completed Block Diagram  
**Transfer Function**

Our initial equations are the translational equation of motion for the payload and the rotational equation of motion for the spool.  

<div class="report-equation">&#92;[mg-T=m&#92;ddot&#123;x&#125;&#92;]</div>


<div class="report-equation">&#92;[Tr-&#123;&#92;tau &#125;&#95;&#123;b&#125;=J&#92;dot&#123;&#92;omega &#125;&#92;]</div>

Kinematic constraints:  

<div class="report-equation">&#92;[&#92;dot&#123;x&#125;=r&#92;omega&#92;]</div>


<div class="report-equation">&#92;[&#92;ddot&#123;x&#125;=r&#92;dot&#123;&#92;omega &#125;&#92;]</div>

Our resulting equation:  

<div class="report-equation">&#92;[(J+m&#123;r&#125;^&#123;2&#125;)&#92;alpha =mgr-&#123;&#92;tau &#125;&#95;&#123;b&#125;&#92;]</div>

Where <span class="report-math">&#92;(J+m&#123;r&#125;^&#123;2&#125;&#92;)</span> is the equivalent rotational inertia accounting for the payload mass located at a distance r from the center of the spool. Using Ampere’s Law, Faraday’s Law of Induction, Ohm’s Law, and the Lorentz Force Law learned from PHYS 2213, we established a table of term definitions to translate from the physical motion of the payload and spool to the electromagnetic current driving said motion.  
	

| Variable | Definition | Units |
| :---: | :---: | :---: |
| <span class="report-math">&#92;(&#123;k&#125;&#95;&#123;g&#125;&#92;)</span> | Geometry correction factor | Dimensionless |
| <span class="report-math">&#92;(&#92;sigma&#92;)</span> | Electrical conductivity | S/m |
| <span class="report-math">&#92;(V&#92;)</span> | Effective conductor volume | m³ |
| <span class="report-math">&#92;(R&#92;)</span> | Effective braking radius | m |
| <span class="report-math">&#92;(&#123;&#92;mu &#125;&#95;&#123;0&#125;&#92;)</span> | Permeability of free space | H/m |
| <span class="report-math">&#92;(N&#92;)</span> | Number of coil turns | Dimensionless |
| <span class="report-math">&#92;(&#123;l&#125;&#95;&#123;g&#125;&#92;)</span> | Total magnetic air-gap length | m |
| <span class="report-math">&#92;(&#123;K&#125;&#95;&#123;b&#125;&#92;)</span> | Electromagnetic braking constant | N·m·s/A² |
| <span class="report-math">&#92;(I&#92;)</span> | Electromagnet current | A |
| <span class="report-math">&#92;(&#92;omega&#92;)</span> | Angular velocity | rad/s |

<div class="report-equation">&#92;[&#123;K&#125;&#95;&#123;b&#125;=&#123;k&#125;&#95;&#123;g&#125;&#92;sigma V&#123;R&#125;^&#123;2&#125;&#123;&#92;left(&#123;&#92;frac&#123;&#123;&#92;mu &#125;&#95;&#123;0&#125;N&#125;&#123;&#123;l&#125;&#95;&#123;g&#125;&#125;&#125;&#92;right)&#125;^&#123;2&#125;&#92;]</div>

Define <span class="report-math">&#92;(&#123;&#92;tau &#125;&#95;&#123;b&#125;=&#123;K&#125;&#95;&#123;b&#125;&#123;I&#125;^&#123;2&#125;&#92;omega&#92;)</span>

<div class="report-equation">&#92;[&#123;J&#125;&#95;&#123;eq&#125;&#92;alpha +&#123;K&#125;&#95;&#123;b&#125;&#123;I&#125;^&#123;2&#125;&#92;omega =mgr&#92;tag&#123;8&#125;&#92;]</div>


To create a transfer function, we linearized equation 8 with the Taylor Series Expansion:

<div class="report-equation">&#92;[&#123;J&#125;&#95;&#123;eq&#125;&#92;delta &#92;alpha +A&#92;delta &#92;omega =-C&#92;delta I&#92;]</div>


<div class="report-equation">&#92;[&#123;I&#125;&#95;&#123;0&#125;=&#92;sqrt&#123;&#92;frac&#123;mgr/&#123;&#92;omega &#125;&#95;&#123;0&#125;-b&#125;&#123;&#123;K&#125;&#95;&#123;b&#125;&#125;&#125;&#92;]</div>


<div class="report-equation">&#92;[A=b+&#123;K&#125;&#95;&#123;b&#125;&#123;I&#125;&#95;&#123;0&#125;^&#123;2&#125;&#92;]</div>


<div class="report-equation">&#92;[C=2&#123;K&#125;&#95;&#123;b&#125;&#123;I&#125;&#95;&#123;0&#125;&#123;&#92;omega &#125;&#95;&#123;0&#125;&#92;]</div>

| Variable | Definition | Units |
| :---: | :---: | :---: |
| <span class="report-math">&#92;(&#92;delta&#92;)</span> | Small perturbation around equilibrium operating point (<span class="report-math">&#92;(&#123;I&#125;&#95;&#123;o&#125;)&#92;)</span> | m |
| <span class="report-math">&#92;(&#123;&#92;omega &#125;&#95;&#123;o&#125;&#92;)</span> | Steady-state rotation rate | m/s |

We then created the PID feedback loop and incorporated the control law:  

<div class="report-equation">&#92;[e(t)=&#92;omega (t)-&#123;&#92;omega &#125;&#95;&#123;ref&#125;(t)&#92;]</div>


<div class="report-equation">&#92;[I(t)=&#123;K&#125;&#95;&#123;p&#125;e(t)+&#123;K&#125;&#95;&#123;i&#125;&#92;int&#92;limits&#95;&#123;0&#125;^&#123;t&#125;e(&#92;lambda )d&#92;lambda +&#123;K&#125;&#95;&#123;d&#125;&#92;frac&#123;de&#125;&#123;dt&#125;&#92;]</div>

To calculate gains, we took the Laplace transform of the control law, assuming zero initial perturbations: 

<div class="report-equation">&#92;[&#92;Delta I(s)=&#123;K&#125;&#95;&#123;p&#125;&#92;Delta E(s)+&#92;frac&#123;&#123;K&#125;&#95;&#123;i&#125;&#125;&#123;s&#125;&#92;Delta E(s)+&#123;K&#125;&#95;&#123;d&#125;s&#92;Delta E(s)&#92;]</div>

When factoring out the error we get:

<div class="report-equation">&#92;[&#92;Delta I(s)=&#92;left(&#123;&#123;K&#125;&#95;&#123;p&#125;+&#92;frac&#123;&#123;K&#125;&#95;&#123;i&#125;&#125;&#123;s&#125;+&#123;K&#125;&#95;&#123;d&#125;s&#125;&#92;right)&#92;Delta E(s)&#92;]</div>

<div class="report-equation">&#92;[&#123;G&#125;&#95;&#123;c&#125;(s)=&#92;frac&#123;&#92;Delta I(s)&#125;&#123;&#92;Delta E(s)&#125;=&#92;frac&#123;&#123;K&#125;&#95;&#123;d&#125;&#123;s&#125;^&#123;2&#125;+&#123;K&#125;&#95;&#123;p&#125;s+&#123;K&#125;&#95;&#123;i&#125;&#125;&#123;s&#125;&#92;]</div>

<div class="report-equation">&#92;[&#92;boxed&#123;&#92;Delta I(s)=&#92;left(&#123;&#123;K&#125;&#95;&#123;p&#125;+&#92;frac&#123;&#123;K&#125;&#95;&#123;i&#125;&#125;&#123;s&#125;+&#123;K&#125;&#95;&#123;d&#125;s&#125;&#92;right)[&#92;Delta &#92;Omega (s)-&#92;Delta &#123;&#92;Omega &#125;&#95;&#123;ref&#125;(s)]&#125;&#92;]</div>


The closed-loop transfer function helps us to understand how the entire braking system behaves once the PID controller is implemented rather than just on its own. 

<div class="report-equation">&#92;[&#123;J&#125;&#95;&#123;eq&#125;&#92;delta &#92;dot&#123;&#92;omega &#125;+A&#92;delta &#92;omega =-C&#92;delta I&#92;]</div>

Take the Laplace transform: 

<div class="report-equation">&#92;[&#123;J&#125;&#95;&#123;eq&#125;s&#92;Delta &#92;Omega (s)+A&#92;Delta &#92;Omega (s)=-C&#92;Delta I(s)&#92;]</div>

<div class="report-equation">&#92;[(&#123;J&#125;&#95;&#123;eq&#125;s+A)&#92;Delta &#92;Omega (s)=-C&#92;Delta I(s)&#92;]</div>

Substituting our transformed control law into the equation:

<div class="report-equation">&#92;[(&#123;J&#125;&#95;&#123;eq&#125;s+A)&#92;Delta &#92;Omega (s)=-C&#92;frac&#123;&#123;K&#125;&#95;&#123;d&#125;&#123;s&#125;^&#123;2&#125;+&#123;K&#125;&#95;&#123;p&#125;s+&#123;K&#125;&#95;&#123;i&#125;&#125;&#123;s&#125;[&#92;Delta &#92;Omega (s)-&#92;Delta &#123;&#92;Omega &#125;&#95;&#123;ref&#125;(s)]&#92;]</div>

Multiply both sides by s and distribute/collect the angular velocity terms:  

<div class="report-equation">&#92;[[&#123;J&#125;&#95;&#123;eq&#125;&#123;s&#125;^&#123;2&#125;+As+C(&#123;K&#125;&#95;&#123;d&#125;&#123;s&#125;^&#123;2&#125;+&#123;K&#125;&#95;&#123;p&#125;s+&#123;K&#125;&#95;&#123;i&#125;)]&#92;Delta &#92;Omega (s)=C(&#123;K&#125;&#95;&#123;d&#125;&#123;s&#125;^&#123;2&#125;+&#123;K&#125;&#95;&#123;p&#125;s+&#123;K&#125;&#95;&#123;i&#125;)&#92;Delta &#123;&#92;Omega &#125;&#95;&#123;ref&#125;(s)&#92;]</div>

<div class="report-equation">&#92;[[(&#123;J&#125;&#95;&#123;eq&#125;+C&#123;K&#125;&#95;&#123;d&#125;)&#123;s&#125;^&#123;2&#125;+(A+C&#123;K&#125;&#95;&#123;p&#125;)s+C&#123;K&#125;&#95;&#123;i&#125;]&#92;Delta &#92;Omega (s)=C(&#123;K&#125;&#95;&#123;d&#125;&#123;s&#125;^&#123;2&#125;+&#123;K&#125;&#95;&#123;p&#125;s+&#123;K&#125;&#95;&#123;i&#125;)&#92;Delta &#123;&#92;Omega &#125;&#95;&#123;ref&#125;(s)&#92;]</div>

<div class="report-equation">&#92;[&#92;boxed&#123;&#92;frac&#123;&#92;Delta &#92;Omega (s)&#125;&#123;&#92;Delta &#123;&#92;Omega &#125;&#95;&#123;ref&#125;(s)&#125;=&#92;frac&#123;C&#123;K&#125;&#95;&#123;d&#125;&#123;s&#125;^&#123;2&#125;+C&#123;K&#125;&#95;&#123;p&#125;s+C&#123;K&#125;&#95;&#123;i&#125;&#125;&#123;(&#123;J&#125;&#95;&#123;eq&#125;+C&#123;K&#125;&#95;&#123;d&#125;)&#123;s&#125;^&#123;2&#125;+(A+C&#123;K&#125;&#95;&#123;p&#125;)s+C&#123;K&#125;&#95;&#123;i&#125;&#125;=&#92; T(s)&#125;&#92;]</div>


Using the gain block defined previously, we can relate the rotational velocity of the conductive object to the translational velocity of the payload using our previously defined of constraint: 

<div class="report-equation">&#92;[v(t)=r&#92;omega (t)&#92;]</div>

Laplace Transform:

<div class="report-equation">&#92;[&#92;Delta V(s)=r&#92;Delta &#92;Omega (s)&#92;]</div>

<div class="report-equation">&#92;[&#92;boxed&#123;&#123;G&#125;&#95;&#123;v&#125;(s)=&#92;frac&#123;&#92;Delta V(s)&#125;&#123;&#92;Delta &#92;Omega (s)&#125;=r&#125;&#92;]</div>

<div class="report-equation">&#92;[&#123;G&#125;&#95;&#123;total&#125;(s)=&#92;frac&#123;&#92;Delta V(s)&#125;&#123;&#92;Delta &#92;Omega (s)&#125;&#92;frac&#123;&#92;Delta &#92;Omega (s)&#125;&#123;&#92;Delta &#123;&#92;Omega &#125;&#95;&#123;ref&#125;(s)&#125;&#92;]</div>

<div class="report-equation">&#92;[&#123;G&#125;&#95;&#123;total&#125;(s)=r&#92;left(&#123;&#92;frac&#123;C&#123;K&#125;&#95;&#123;d&#125;&#123;s&#125;^&#123;2&#125;+C&#123;K&#125;&#95;&#123;p&#125;s+C&#123;K&#125;&#95;&#123;i&#125;&#125;&#123;(&#123;J&#125;&#95;&#123;eq&#125;+C&#123;K&#125;&#95;&#123;d&#125;)&#123;s&#125;^&#123;2&#125;+(A+C&#123;K&#125;&#95;&#123;p&#125;)s+C&#123;K&#125;&#95;&#123;i&#125;&#125;&#125;&#92;right)&#92;]</div>

<div class="report-equation">&#92;[&#92;boxed&#123;&#92;frac&#123;&#92;Delta V(s)&#125;&#123;&#92;Delta &#123;&#92;Omega &#125;&#95;&#123;ref&#125;(s)&#125;=&#92;frac&#123;rC(&#123;K&#125;&#95;&#123;d&#125;&#123;s&#125;^&#123;2&#125;+&#123;K&#125;&#95;&#123;p&#125;s+&#123;K&#125;&#95;&#123;i&#125;)&#125;&#123;(&#123;J&#125;&#95;&#123;eq&#125;+C&#123;K&#125;&#95;&#123;d&#125;)&#123;s&#125;^&#123;2&#125;+(A+C&#123;K&#125;&#95;&#123;p&#125;)s+C&#123;K&#125;&#95;&#123;i&#125;&#125;&#125;&#92;]</div>


**PID Math: Calculating Gains**  
Take Laplace Transform of control law:

<span class="report-math">&#92;(&#92;Delta I(s)=&#92;left(&#123;&#123;K&#125;&#95;&#123;p&#125;+&#92;frac&#123;&#123;K&#125;&#95;&#123;i&#125;&#125;&#123;s&#125;+&#123;K&#125;&#95;&#123;d&#125;s&#125;&#92;right)E(s)&#92;)</span> so the controller TF is <span class="report-math">&#92;(D(s)=&#92;frac&#123;&#92;Delta I(s)&#125;&#123;E(s)&#125;=&#92;left(&#123;&#123;K&#125;&#95;&#123;p&#125;+&#92;frac&#123;&#123;K&#125;&#95;&#123;i&#125;&#125;&#123;s&#125;+&#123;K&#125;&#95;&#123;d&#125;s&#125;&#92;right)&#92;)</span>

Closed-loop transfer function:

<div class="report-equation">&#92;[T(s)=&#92;frac&#123;C(&#123;K&#125;&#95;&#123;d&#125;&#123;s&#125;^&#123;2&#125;+&#123;K&#125;&#95;&#123;p&#125;s+&#123;K&#125;&#95;&#123;i&#125;)&#125;&#123;(&#123;J&#125;&#95;&#123;eq&#125;+C&#123;K&#125;&#95;&#123;d&#125;)&#123;s&#125;^&#123;2&#125;+(A+C&#123;K&#125;&#95;&#123;p&#125;)s+C&#123;K&#125;&#95;&#123;i&#125;&#125;&#92;]</div>

where Kd is the gain associated with derivative control, Kp is the gain associated with proportional control, and Ki is the gain associated with integral control.

The goal is to choose Kd, Kp, and Ki so the poles of the TF are far enough on the left half of the s-plane such that the system response is fast and stable with minimal oscillations.

Characteristic equation:   

<div class="report-equation">&#92;[&#123;(J&#125;&#95;&#123;eq&#125;+C&#123;K&#125;&#95;&#123;d&#125;)&#123;s&#125;^&#123;2&#125;+(A+C&#123;K&#125;&#95;&#123;p&#125;)s+C&#123;K&#125;&#95;&#123;i&#125;=0&#92;]</div>

matching this to the typical second-order characteristic equation:

<div class="report-equation">&#92;[&#123;s&#125;^&#123;2&#125;+2&#92;zeta &#123;&#92;omega &#125;&#95;&#123;n&#125;s+&#123;&#92;omega &#125;&#95;&#123;n&#125;^&#123;2&#125;=0.&#92;]</div>

The resulting equations are:  
<span class="report-math">&#92;(&#92;frac&#123;A+C&#123;K&#125;&#95;&#123;p&#125;&#125;&#123;&#123;J&#125;&#95;&#123;eq&#125;+C&#123;K&#125;&#95;&#123;d&#125;&#125;=2&#92;varsigma &#123;&#92;omega &#125;&#95;&#123;n&#125;&#92;)</span> and <span class="report-math">&#92;(&#92;frac&#123;C&#123;K&#125;&#95;&#123;i&#125;&#125;&#123;&#123;J&#125;&#95;&#123;eq&#125;+C&#123;K&#125;&#95;&#123;d&#125;&#125;=&#123;&#92;omega &#125;&#95;&#123;n&#125;^&#123;2&#125;&#92;)</span>   
There are 3 unknowns and two equations, so set Kd to 0 for now and simulate later. As a result, 

<span class="report-math">&#92;(&#123;K&#125;&#95;&#123;p&#125;=&#92;frac&#123;2&#92;zeta &#123;&#92;omega &#125;&#95;&#123;n&#125;&#123;J&#125;&#95;&#123;eq&#125;-A&#125;&#123;C&#125;&#92;)</span> and <span class="report-math">&#92;(&#123;K&#125;&#95;&#123;i&#125;=&#92;frac&#123;&#123;&#92;omega &#125;&#95;&#123;n&#125;^&#123;2&#125;&#123;J&#125;&#95;&#123;eq&#125;&#125;&#123;C&#125;&#92;)</span>. 

Now determine damping ratio and natural frequency;  
Use the maximum allowable overshoot Mp to help solve for damping ratio:

<div class="report-equation">&#92;[&#92;zeta =&#92;frac&#123;-ln(&#123;M&#125;&#95;&#123;p&#125;)&#125;&#123;&#92;sqrt&#123;&#123;&#92;pi &#125;^&#123;2&#125;+l&#123;n&#125;^&#123;2&#125;(&#123;M&#125;&#95;&#123;p&#125;)&#125;&#125;&#92;]</div>

Setting Mp\=1.5% as a starting point, the damping ratio becomes 0.8.  
Use settling time to solve for natural frequency:  

<div class="report-equation">&#92;[&#123;&#92;omega &#125;&#95;&#123;n&#125;=&#92;frac&#123;4&#125;&#123;&#92;zeta &#123;t&#125;&#95;&#123;s&#125;&#125;&#92;]</div>

The settling time is related to the drop height h where we want x(ts)\<h and:  

<div class="report-equation">&#92;[x(t)=r&#92;int&#92;limits&#95;&#123;0&#125;^&#123;t&#125;&#92;omega (&#92;lambda )d&#92;lambda.&#92;]</div>

Choose a time that allows the controller to settle before the payload reaches the ground. Our success criterion is for the payload to reach the group at a velocity of <span class="report-math">&#92;(ẋ&#92;leq 3&#92; m/s&#92;)</span> and land within a <span class="report-math">&#92;(50&#92; ft&#92; (15.24&#92; m)&#92;)</span> radius of the target. 

However, going back to the initial reason for implementing this controller, we don’t know what the mass is until the competition starts nor the environmental factors such as wind speed. To calculate the range of gains ahead of time, we should follow this procedure:

1. Calculate the gains for a nominal payload mass.  
2. Keep those gains constant.  
3. Simulate the nonlinear system across the entire payload mass range.  
4. Record the landing speed error for each mass.  
5. Adjust the gains to minimize the worst-case landing speed error while respecting current limits.

**Comparison to other systems**

Using the passive braking system, payloads with weight <span class="report-math">&#92;(W&#92;leq 1.58&#92; lbs&#123;&#92; &#125;&#92;)</span>meet the drop speed requirement. Payloads with <span class="report-math">&#92;(W&#92;geq 0.9&#92; lbs&#123;&#92; &#125;&#92;)</span>meet the drop radius requirement. This aligns with physical expectations for this system: if the passive magnet is tuned to 1.58 lbs, all weights below this value will drop slower; however, the longer drop time of lighter payloads makes them more susceptible to wind drift and failure to meet the drop radius requirement. The expected wind velocity is <span class="report-math">&#92;(&#123;v&#125;&#95;&#123;wind&#125;=1&#92; m/s&#92;)</span>, uniform across the drop distance. The drag against the wind velocity is calculated from the 11 x 9 in. face of the airdrop bounding box with <span class="report-math">&#92;(&#123;C&#125;&#95;&#123;d&#125;=1.05&#92;)</span>. The range of weights that satisfy both requirements is <span class="report-math">&#92;(0.9&#92;leq W&#92;leq 1.58&#92; lbs&#92;)</span>, which is 45% of the possible weight distribution.  
![Report figure 4](./report-images/image4.png)  
Figures 4, 5, and 6: Performance Graphs of Passive Braking System

Using the PID controller, all payloads meet the drop speed requirement, and payloads with <span class="report-math">&#92;(W&#92;geq 0.11&#92; lbs&#92;)</span> meet the drop radius requirement. Nearly all payloads (99.9%) meet both requirements.   
![Report figure 5](./report-images/image5.png)  
Figures 7, 8, and 9: Performance Graphs of PID Controller System

The system response of the PID controller with respect to time was also simulated:  
![Report figure 6](./report-images/image6.png)  
Figures 10 and 11: System Response of PID Controller System

At the max weight of 3 lbs, the coil must be able to supply a current of 0.6A, which is well within   
what a commonly used 5 V source can deliver (as long as the total coil resistance stays below roughly 8 Ω) 

**Conclusion**

The PID controller is a clear improvement over the passive braking system, increasing the number of passable payload weights by over 2x. This large performance margin justifies the costs of implementing a more complex PID controller (e.g. requiring electrical integration and additional parts such as sensors). Through our work on this project, the CUAir team will be able to begin R\&D on the drop system and verify our math and design.

**References**  
\[1\] “Competitions,” *Student Unmanned Aerial Systems (SUAS)*. \[Online\]. Available: [https\://suas-competition.org/competitions](https://suas-competition.org/competitions)

\[2\] “Understanding Eddy Currents: What They Are and Why They Matter,” *Permag*, Apr. 8, 2026\. \[Online\]. Available: [https\://www\.permag.com/understanding-eddy-currents-what-they-are-and-why-they-matter/](https://www.permag.com/understanding-eddy-currents-what-they-are-and-why-they-matter/?utm_source=chatgpt.com)

\[3\] O. Keijzers, “How Does a Drone Payload Release Mechanism Work?,” *Acecore Technologies*, Apr. 9, 2026\. \[Online\]. Available: [https\://acecoretechnologies.com/how-does-a-drone-payload-release-mechanism-work/](https://acecoretechnologies.com/how-does-a-drone-payload-release-mechanism-work/?utm_source=chatgpt.com)
