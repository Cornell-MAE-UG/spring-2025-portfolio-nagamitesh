---
layout: project
title: Wind Blade Project
description: Wind Blade Final Project for Fluids/Heat Transfer Lab
technologies: [Fluids, Airfoils]
image: /assets/images/wind-tunnel.jpg
---

![CAD model of the twisted NACA 6412 blade]({{ "/assets/images/cad-blade.jpg" | relative_url }}){: width="55%" style="display:block; margin:0 auto;"}
 
## Project overview
 
Our team designed a three-bladed wind turbine rotor to maximize shaft power at 7 m/s and 1,000 RPM, then tested it in the wind tunnel to see if the peak landed there. The constraints were a 6 in maximum blade length, an axial extent under 2 in, and a top speed of 2,000 RPM.
 
## Design process
 
We chose the NACA 6412 airfoil for its high predicted lift-to-drag ratio at Re ≈ 50,000, and twisted the blade across 20 radial stations to hold a 3.75° angle of attack along the span. We used the full 6 in span with a constant 2 in chord to maximize the swept area. Before printing, we checked bending stress (about 0.06 MPa, far below the material's strength), brake torque capacity, and ANSYS natural frequencies.
 
![XFOIL lift-to-drag ratio vs. angle of attack for the NACA 6412]({{ "/assets/images/xfoil-clcd.jpg" | relative_url }}){: width="70%" style="display:block; margin:0 auto;"}
*XFOIL-predicted C<sub>L</sub>/C<sub>D</sub> for the NACA 6412 at Re = 50,000. The peak set the 3.75° design angle.*
 
## Testing and results
 
We tested eight wind speeds from 3.8 to 9.0 m/s, stepping up a torque brake at each speed to sweep rotor speed while logging power. The best recorded point was **2.962 W at 7.39 m/s and 1,747 RPM**: close to the design wind speed, but well above the design RPM. The brake ran out of capacity before the rotor stalled, so the true peak wasn't captured. Next steps are a stronger brake and repeated sweeps.
 
![Measured shaft power vs. rotor speed for eight wind speeds]({{ "/assets/images/power-vs-rpm.jpg" | relative_url }}){: width="90%" style="display:block; margin:0 auto;"}
*Shaft power vs. rotor speed for all eight wind speeds. The star marks the 2.962 W peak; the dashed line marks 1,000 RPM.*
 
## My contribution
 
I handled airfoil and design wind-speed selection. I compared NACA 6412, 6409 and 4409 using XFOIL polars and chose the 6412 for its lift-to-drag ratio and thicker, stronger section. I set the 3.75° design angle of attack that drove the blade twist, and sized the 7 m/s design speed using a Reynolds number estimate (≈ 57,000) so the blade operates where the airfoil data is valid. I also contributed to the report, test procedure, experimentation, and presentation. 

[Look at our Final Project Report!]({{ "/assets/4272final.pdf" | relative_url }}) in PDF format.