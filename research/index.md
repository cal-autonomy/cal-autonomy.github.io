---
title: Research
nav:
  order: 1
  tooltip: Research thrusts and testbeds
---

# {% include icon.html icon="fa-solid fa-microscope" %}Research

Our research develops **certifiable control, learning, and autonomy for aerospace and robotic systems under uncertainty**: algorithms with formal guarantees on safety and performance that are also minimally conservative and scalable enough to run on real vehicles.

Two principles guide our work.
First, rather than bounding uncertainty in a worst-case manner, we **actively estimate and compensate for it**, and rigorously account for the estimation error in our guarantees.
Second, we use **machine learning not to replace guarantees but to scale them**, improving performance and broadening the systems our methods apply to.
Aerial robotics and advanced air mobility serve as the application domain that both motivates and validates our research.

<div class="thrusts">
  <a class="thrust t1" href="#thrust-1-certified-control-under-uncertainty">
    <span class="thrust-tag">Thrust 1</span>
    <span class="thrust-title">Certified Control under Uncertainty</span>
    <span class="thrust-text">Uncertainty compensation integrated with constrained control, tube-certified tracking, and agile flight</span>
  </a>
  <a class="thrust t2" href="#thrust-2-learning-enabled-adaptive-control-for-large-uncertainties">
    <span class="thrust-tag">Thrust 2</span>
    <span class="thrust-title">Learning-Enabled Adaptive Control for Large Uncertainties</span>
    <span class="thrust-text">Adaptive parameter-varying control, made scalable with learned controllers and certificates</span>
  </a>
  <a class="thrust t3" href="#thrust-3-safe-autonomy-in-dynamic-uncertain-environments">
    <span class="thrust-tag">Thrust 3</span>
    <span class="thrust-title">Safe Autonomy in Dynamic, Uncertain Environments</span>
    <span class="thrust-text">Carrying guarantees up to learned policies, planning, and decision-making</span>
  </a>
</div>
<a class="thrust-band" href="#applications-and-testbeds">
  <span class="thrust-title">Applications &amp; Testbeds: Aerial Robotics and Advanced Air Mobility</span>
  <span class="thrust-text">motivate and validate all three thrusts</span>
</a>

{% include section.html %}

## Thrust 1: Certified Control under Uncertainty

Safety-critical vehicles must satisfy hard state and input constraints, such as angle-of-attack limits, actuator saturation, and obstacle clearance, under uncertainties that are often non-parametric and time-varying.
We develop controllers with certified transient performance under such uncertainties, built on two complementary ideas: actively estimating and compensating for the uncertainty, and certifying the remaining deviations through tubes around nominal trajectories that constrained controllers and planners can use directly.

- **Uncertainty compensation for constrained control.** Our uncertainty compensation-based reference governor integrates 𝓛<sub>1</sub> adaptive control with a reference governor, using uniform transient bounds to tighten constraints and guarantee robust constraint satisfaction [1]. We extended this idea to robust adaptive MPC [2] and applied reference governors to enforce the flight-envelope constraints of lift+cruise VTOL aircraft [3].
- **Tube-certified tracking and agile flight.** Robust control contraction metrics enable convex synthesis of nonlinear tracking controllers together with invariant tubes that serve directly as safety margins for motion planning [4]. On hardware, 𝓛<sub>1</sub>Quad augments geometric control of quadrotors with 𝓛<sub>1</sub> adaptive control, providing performance guarantees and accurate agile tracking under diverse uncertainties [5].
{:.left}

{% include video.html id="18-2OqTRJ50" caption="𝓛<sub>1</sub>Quad: agile quadrotor flight under unknown payload, ground effect, propeller damage, and downwash [5]" %}

**Key papers**

1. P. Zhao, I. Kolmanovsky, and N. Hovakimyan. "Integrated adaptive control and reference governors for constrained systems with state-dependent uncertainties." *IEEE Transactions on Automatic Control*, 2024.
2. R. Tao, P. Zhao, I. Kolmanovsky, and N. Hovakimyan. "Robust adaptive MPC in the presence of nonlinear time-varying uncertainties: An uncertainty compensation approach." *Automatica*, 2026.
3. P. Zhao, A. Hallmark, and J. D. Larson. "Constrained control of lift-plus-cruise VTOL aircraft using reference governors." *AIAA SciTech Forum*, 2025.
4. P. Zhao, A. Lakshmanan, K. Ackerman, A. Gahlawat, M. Pavone, and N. Hovakimyan. "Tube-certified trajectory tracking for nonlinear systems with robust control contraction metrics." *IEEE Robotics and Automation Letters*, 2022.
5. Z. Wu, S. Cheng, P. Zhao, et al. "𝓛<sub>1</sub>Quad: 𝓛<sub>1</sub> adaptive augmentation of geometric control for agile quadrotors with performance guarantees." *IEEE Transactions on Control Systems Technology*, 2025.
{:.left}

{% include section.html %}

## Thrust 2: Learning-Enabled Adaptive Control for Large Uncertainties

Uncertainty compensation assumes enough control authority to cancel the uncertainty and a nominal behavior worth restoring.
Neither holds when uncertainties are large: a drone that loses most of the effectiveness of one propeller cannot recover its nominal agility, and an eVTOL aircraft's dynamics change drastically across its flight envelope.
In such cases the controller itself should adapt.
We develop nonlinear parameter-varying (NPV) control that accounts for nonlinear dynamics, schedules on uncertainties estimated online, and uses learning to scale to realistic vehicles.

- **From adaptive LPV to NPV control.** Our robust adaptive linear parameter-varying (LPV) controllers adjust the desired closed-loop dynamics with operating conditions while compensating for uncertainties, including unmatched ones [1, 2]. Parameter-dependent control Lyapunov functions remove the reliance on LPV approximations, stabilizing systems through up to a 95% loss of control effectiveness [3].
- **Learning certified controllers.** Neural-NPV control uses neural networks to jointly learn a parameter-dependent controller and Lyapunov function under input constraints, overcoming the scalability and structural limits of sum-of-squares synthesis [4]. In flight tests in fan-generated wind, scheduling the learned controller on online disturbance estimates kept the position error at about 3 cm RMS, roughly four times smaller than the PX4 baseline.
{:.left}

{% include video.html id="zPe7HVBc5_I" caption="Neural-NPV control: a quadrotor holding position in wind from a large fan [4]" %}

**Key papers**

1. P. Zhao, S. Snyder, N. Hovakimyan, and C. Cao. "Robust adaptive control of linear parameter-varying systems with unmatched uncertainties." *Journal of Guidance, Control, and Dynamics*, 2024.
2. S. Snyder, P. Zhao, and N. Hovakimyan. "Adaptive control for linear parameter-varying systems with application to a VTOL aircraft." *Aerospace Science and Technology*, 2021.
3. P. Zhao. "Parameter-dependent control Lyapunov functions for stabilizing nonlinear parameter-varying systems." *IEEE Control Systems Letters*, 2025.
4. M. A. K. Niloy, A. Hallmark, Y. Cheng, and P. Zhao. "Neural-NPV control: Learning parameter-dependent controllers and Lyapunov functions." *IEEE Control Systems Letters*, 2026.
{:.left}

{% include section.html %}

## Thrust 3: Safe Autonomy in Dynamic, Uncertain Environments

Low-level guarantees are necessary but not sufficient: autonomous vehicles must also decide where to go and how to avoid obstacles in environments that change from one mission to the next.
These decisions are increasingly made by learned policies and generative planners, which are flexible but come with few guarantees.
We carry the guarantees of Thrusts 1–2 up to the decision-making layer, so that learned and planning components can be used safely on real vehicles.

- **Robustifying learned policies.** Uncertainty compensation makes reinforcement learning (RL) policies trained in nominal simulation robust to perturbations at deployment, in simulation and real-world experiments [1].
- **Safe learning and planning.** Disturbance-observer-based control barrier functions guarantee safety throughout RL while improving sample efficiency [2]; related work synthesizes control barrier functions under input constraints [3] and reduces the conservatism of safety-critical MPC [4]. We also enforce dynamic feasibility of diffusion-generated trajectories while tracking them via iterative LQR [5].
{:.left}

{% include video.html id="YQTeHPXmLGM" caption="Improving the robustness of RL policies with 𝓛<sub>1</sub> adaptive control [1]" %}

**Key papers**

1. Y. Cheng, P. Zhao, F. Wang, D. J. Block, and N. Hovakimyan. "Improving the robustness of reinforcement learning policies with 𝓛<sub>1</sub> adaptive control." *IEEE Robotics and Automation Letters*, 2022.
2. Y. Cheng, P. Zhao, and N. Hovakimyan. "Safe and efficient reinforcement learning using disturbance-observer-based control barrier functions." *Learning for Dynamics and Control (L4DC)*, 2023.
3. P. Zhao, R. Ghabcheloo, Y. Cheng, H. Abdi, and N. Hovakimyan. "Convex synthesis of control barrier functions under input constraints." *IEEE Control Systems Letters*, 2023.
4. H. Abdi, P. Zhao, N. Hovakimyan, and R. Ghabcheloo. "Model predictive control barrier functions: Guaranteed safety with reduced conservatism and shortened horizon." *American Control Conference*, 2024.
5. V. Sharma, P. Zhao, and N. Hovakimyan. "Simultaneous feasibility enforcement and tracking of diffusion-generated trajectories via iterative LQR." *IEEE Conference on Decision and Control*, 2026.
{:.left}

{% include section.html %}

## Applications and Testbeds

**Aerial robotics and advanced air mobility** motivate and validate all three thrusts.
Lift+cruise eVTOL aircraft, with many actuators and dynamics that change drastically across hover, transition, and cruise, are a natural target for our methods.
Earlier, as part of NASA's Learn-to-Fly effort, we developed adaptive control with switched reference models that enabled rapid adaptation of a UAV in flight tests [1].
We also collaborate on aerial robots for infrastructure, including a spraying drone for building maintenance and UAV-borne radar for measuring snow and ice.

**Testbeds.**
Our lab operates an indoor flight arena (6.2 m × 5.7 m × 3 m) with an eight-camera OptiTrack motion-capture system, research quadrotors of several sizes, a two-degree-of-freedom drone testbed, and a custom-built lift+cruise eVTOL prototype.
Together with an AI workstation (NVIDIA RTX 5090 GPU) for training learning-based controllers and running large-scale simulations, these platforms let us take each method from simulation to flight.
See [Facility](../facility) for photos.

{% capture content %}

{% include figure.html image="images/facility/drone-platforms.jpg" caption="Research drones" link="facility" %}
{% include figure.html image="images/facility/2dof-platform.jpg" caption="2-DOF drone testbed" link="facility" %}
{% include figure.html image="images/facility/vtol.jpg" caption="Lift+cruise eVTOL prototype" link="facility" %}

{% endcapture %}

{% include grid.html content=content %}

**Key papers**

1. S. Snyder, P. Zhao, and N. Hovakimyan. "𝓛<sub>1</sub> adaptive control with switched reference models: Application to Learn-to-Fly." *Journal of Guidance, Control, and Dynamics*, 2022.
{:.left}

{% include section.html %}

## Past Projects

**AI for sustainable agricultural management.**
We developed intelligent crop management based on deep reinforcement learning and crop simulations, improving yields while reducing fertilizer and irrigation use, and used imitation learning to obtain policies that rely only on readily measurable states.
See our papers at IJCAI 2023, CVPR Workshops 2022 and 2024 on the [Publications](../publications) page.

{% include section.html %}

## Sponsors

We gratefully acknowledge support from the National Science Foundation (including an NSF CAREER award), the NASA Alabama Space Grant Consortium, and the University of Alabama.
