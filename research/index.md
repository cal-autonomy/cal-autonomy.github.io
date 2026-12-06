---
title: Research
nav:
  order: 1
  tooltip: Research highlights
---

# {% include icon.html icon="fa-solid fa-microscope" %}Research

Our research spans robust and adaptive control, safe learning-enabled control, and control of aerospace and robotic vehicles, with experimental validation on real flight platforms.

- [Robust and adaptive control for safety-critical systems](#robust-and-adaptive-control-for-safety-critical-systems)
- [Safe and robust learning-enabled control](#safe-and-robust-learning-enabled-control)
- [Control of aerospace and robotic vehicles](#control-of-aerospace-and-robotic-vehicles)
- [AI for sustainable agricultural management](#ai-for-sustainable-agricultural-management)
{:.left}

{% include section.html %}

## Robust and adaptive control for safety-critical systems

Many real-world systems have complex nonlinear dynamics and need to operate in dynamic environments subject to model uncertainties due to physical failures, unmodeled dynamics, and external disturbances.
High-performance control algorithms that account for nonlinear and uncertain dynamics are crucial for ensuring the safety and efficiency of these systems.
Over the years, we have developed adaptive and robust control algorithms that achieve efficient control of uncertain systems, with formal guarantees of both safety and performance.
Highlights include:

- tube-certified robust control of nonlinear uncertain systems based on contraction theory [1, 2]
- adaptive control of systems with large operating envelopes [3, 4, 5]
- integrated adaptive control and reference governors/MPC for efficient constrained control of uncertain systems [6, 7]
{:.left}

{% include video.html id="mrN5iQo7NxE" caption="Tube-certified trajectory tracking with robust control contraction metrics" %}

**Relevant publications**

1. P. Zhao, A. Lakshmanan, K. Ackerman, A. Gahlawat, M. Pavone, and N. Hovakimyan. "Tube-certified trajectory tracking for nonlinear systems with robust control contraction metrics." *IEEE Robotics and Automation Letters*, 2022.
2. P. Zhao, Z. Guo, and N. Hovakimyan. "Robust nonlinear tracking control with exponential convergence using contraction metrics and disturbance estimation." *Sensors*, 2022.
3. P. Zhao, S. Snyder, N. Hovakimyan, and C. Cao. "Robust adaptive control of linear parameter-varying systems with unmatched uncertainties." *Journal of Guidance, Control, and Dynamics*, 47(10): 2085–2102, 2024.
4. S. Snyder, P. Zhao†, and N. Hovakimyan. "L1 adaptive control with switched reference models: Application to Learn-to-Fly." *Journal of Guidance, Control, and Dynamics*, 45(12): 2229–2242, 2022.
5. S. Snyder, P. Zhao, and N. Hovakimyan. "Adaptive control for linear parameter-varying systems with application to a VTOL aircraft." *Aerospace Science and Technology*, 112: 106621, 2021.
6. P. Zhao, I. Kolmanovsky, and N. Hovakimyan. "Integrated adaptive control and reference governors for constrained systems with state-dependent uncertainties." *IEEE Transactions on Automatic Control*, 69(5): 3158–3173, 2024.
7. R. Tao, P. Zhao, I. Kolmanovsky, and N. Hovakimyan. "Robust adaptive MPC using uncertainty compensation." *American Control Conference*, pp. 1873–1878, 2024.
{:.left}

{% include section.html %}

## Safe and robust learning-enabled control

We develop safe and robust learning-enabled control algorithms by holistically integrating machine learning with robust and adaptive control theory.
In particular, we leverage adaptive control to actively compensate for uncertainties induced by environmental changes (in a model-free setting) or by inaccuracies of the learned dynamics (in a model-based setting).
This uncertainty-compensation approach enables fast reactions to sudden changes in dynamics and less conservative performance with a poorly learned dynamics model, compared to robust approaches without uncertainty compensation.

{% include video.html id="YQTeHPXmLGM" caption="Improving the robustness of reinforcement learning policies with L1 adaptive control" %}

{% include video.html id="IozpM7Onp6I" caption="Safe model-free reinforcement learning using disturbance-observer-based control barrier functions" %}

**Relevant publications**

1. Y. Cheng, P. Zhao, F. Wang, D. J. Block, and N. Hovakimyan. "Improving the robustness of reinforcement learning policies with L1 adaptive control." *IEEE Robotics and Automation Letters*, 2022.
2. Y. Cheng, P. Zhao, and N. Hovakimyan. "Safe model-free reinforcement learning using disturbance-observer-based control barrier functions." *Conference on Learning for Dynamics and Control*, 2023.
3. P. Zhao, Z. Guo, Y. Cheng, A. Gahlawat, H. Kang, and N. Hovakimyan. "Guaranteed nonlinear tracking under learned dynamics with contraction metrics and disturbance estimation." *Robotics*, 13(7): 99, 2024.
4. A. Gahlawat, P. Zhao, A. Patterson, N. Hovakimyan, and E. A. Theodorou. "L1-GP: L1 adaptive control with Bayesian learning." *Conference on Learning for Dynamics and Control*, 2020.
{:.left}

{% include section.html %}

## Control of aerospace and robotic vehicles

We develop advanced control algorithms for aerospace and robotic vehicles to ensure their safe and efficient operation in challenging environments.
The video below demonstrates the performance of our adaptive geometric controller in scenarios including unknown payload, ground effect, propeller damage, downwash, and sudden payload changes.

{% include video.html id="18-2OqTRJ50" caption="L1Quad: L1 adaptive augmentation of geometric control for agile quadrotors" %}

**Relevant publications**

1. Z. Wu, S. Cheng, P. Zhao, et al. "L1Quad: L1 adaptive augmentation of geometric control for agile quadrotors with performance guarantees." *IEEE Transactions on Control Systems Technology*, 33(2): 597–612, 2025.
2. Z. Wu, C. Sheng, K. A. Ackerman, A. Gahlawat, A. Lakshmanan, P. Zhao, and N. Hovakimyan. "L1 adaptive augmentation for geometric tracking control of quadrotors." *IEEE International Conference on Robotics and Automation*, 2022.
3. P. Zhao, A. Hallmark, and J. D. Larson. "Constrained control of lift-plus-cruise VTOL aircraft using reference governors." *AIAA SciTech 2025 Forum*, p. 0934, 2025.
{:.left}

{% include section.html %}

## AI for sustainable agricultural management

The world's agricultural system faces significant challenges in closing the gap between the food produced today and that needed to feed a population of 9.6 billion by 2050, while reducing environmental impacts.
In this project, we envisioned an intelligent agricultural management system based on deep reinforcement learning (RL) and crop simulations (e.g., DSSAT), which can improve crop yields while reducing the use of resources such as fertilizer and irrigation water compared to expert-suggested management practices.
We also leveraged imitation learning (IL) to train practically implementable management policies that use only state information that is easily accessible in the real world.

{% include figure.html image="images/research/crop-management.png" caption="Intelligent crop management framework" width="90%" %}

**Relevant publications**

1. J. Wu, Z. Lai, S. Chen, R. Tao, P. Zhao, and N. Hovakimyan. "The new agronomists: Language models are experts in crop management." *IEEE/CVF CVPR Workshops*, pp. 5346–5356, 2024.
2. R. Tao, P. Zhao, J. Wu, N. F. Martin, M. T. Harrison, C. Ferreira, Z. Kalantari, and N. Hovakimyan. "Optimizing crop management with reinforcement learning and imitation learning." *IJCAI*, pp. 6228–6236, 2023.
3. J. Wu, R. Tao, P. Zhao, N. Martin, and N. Hovakimyan. "Optimizing nitrogen management with deep reinforcement learning and crop simulations." *IEEE/CVF CVPR Workshops*, 2022.
{:.left}
