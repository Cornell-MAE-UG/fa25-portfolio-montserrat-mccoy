---
layout: project
title: Small Wind Turbine Design and Experimental Validation
description: Aerodynamic Design, Computational Modeling, and Wind Tunnel Testing
technologies: [MATLAB, CAD, LabVIEW, Aerodynamic Modeling, Experimental Testing]
image: /assets/images/windturbine.png
permalink: /MAE4272WindTurbine/
---

*MAE 4272 – Fluids and Heat Transfer Laboratory | Cornell University*

### Project Overview

As part of a four-person engineering team, I worked on the design, fabrication, and experimental evaluation of a small-scale, three-bladed horizontal-axis wind turbine. Our objective was to maximize mechanical power production while operating within the geometric, structural, and hardware constraints of the wind tunnel apparatus. We targeted a power output of approximately 2 W at a freestream wind velocity of 5.3 m/s and a tip-speed ratio of 5.

### Design and Modeling

Our team developed a MATLAB model based on blade element theory to estimate aerodynamic loading, torque, power production, and bending stresses. Drawing on previous experimental results, we selected a NACA 4412 airfoil and developed a tapered and twisted blade geometry to maintain a consistent angle of attack along the blade span at the design operating condition. We iterated on the target angle of attack, reducing it from 5° to 2° to remain within the predicted power limits of the testing apparatus. The final geometry balanced aerodynamic performance, structural integrity, and manufacturing constraints.

<figure style="text-align: center; margin-bottom: 20px;">
  <img src="{{ '/assets/images/wtcad.png' | relative_url }}"
       alt="Final wind turbine blade CAD geometry"
       style="width: 100%;">

  <figcaption style="margin-top: 8px; font-size: 14px; color: #555;">
    Final NACA 4412 blade geometry incorporating spanwise taper and twist.
  </figcaption>
</figure>

### Experimental Testing and Results

The fabricated turbine was tested in Cornell's Big Blue wind tunnel at three different wind velocities. Using a magnetic-particle brake and LabVIEW data acquisition, we varied the mechanical loading and generated power curves as functions of rotational speed and tip-speed ratio. The turbine achieved a peak measured power of 0.533 W at 1859 RPM, compared with a predicted output of 1.95 W at the design point. Although the turbine underperformed relative to predictions, the experimental results highlighted limitations in the aerodynamic model, including Reynolds number effects, simplified flow assumptions, and the importance of accounting for startup and stall behavior. These findings informed recommendations for a second design iteration.

<figure style="text-align: center; margin-bottom: 20px;">
  <img src="{{ '/assets/images/windturbine.png' | relative_url }}"
       alt="Experimental mechanical power curves"
       style="width: 100%;">

  <figcaption style="margin-top: 8px; font-size: 14px; color: #555;">
    Measured mechanical power as a function of rotational speed under varying freestream wind velocities.
  </figcaption>
</figure>

### My Contribution

I contributed to the development of the aerodynamic model in MATLAB and the creation of the blade geometry in CAD, translating analytical design parameters into a manufacturable blade. I also worked on developing the experimental testing methodology, processing experimental measurements, generating performance curves, and evaluating the turbine against its original design objectives. Through this project, I strengthened my ability to connect analytical modeling with physical testing, identify sources of uncertainty, and translate experimental findings into actionable engineering design improvements.
