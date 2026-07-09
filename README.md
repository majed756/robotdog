# Quadruped Robot: Initial Mechanical Design

This repository contains the initial mechanical design blueprint for a simplified, education-focused quadruped (4-legged) robot. The primary objective of this project is to explore and understand the core mechanical principles of robot locomotion, static stability, and joint actuation.

---

## 1. Chassis and Body Structure
* **Design Layout:** A lightweight, rigid rectangular box-shaped chassis acting as the main structural spine.
* **Component Distribution:** Internal packaging is optimized by placing the heaviest components (such as the battery pack) at the lowest possible point within the chassis to maintain a low Center of Gravity (CoG). The microcontroller, servo driver board, and routing channels sit on the upper tier to isolate them from physical stress and organize wiring cleanly.

## 2. Leg Design & Degrees of Freedom (DoF)
To balance kinematic capabilities with mechanical simplicity, the robot utilizes a **2 DoF per leg** configuration, resulting in a total of **8 active joints** for the entire assembly.

* **Hip Joint:** Facilitates forward and backward swing (**Pitch** axis).
* **Knee Joint:** Facilitates extension and contraction (**Pitch** axis).

> *Note: Roll and Yaw rotations at the hip are purposely omitted in this educational prototype to simplify mechanical linkages, minimize structural weight, and streamline inverse kinematics control loops.*

---

## 3. Actuator Selection
For a rapid prototyping phase, **RC Servo Motors** are selected due to their integrated position control loops, direct digital interfacing, and simplicity.

* **Selected Motor:** **MG996R** (or equivalent metal-gear high-torque servo).
* **Key Specifications:** 
  * Operating Voltage: 4.8V to 6.0V
  * Stall Torque: ~11 kg·cm at 6.0V
  * Gear Type: All Metal Gears
  * Weight: ~55g

---

## 4. Preliminary Torque Calculation (Statics)
To verify that the selected actuators can support the structural load, we analyze the **worst-case static scenario**: a single leg fully extended horizontally, maximizing the moment arm relative to the knee joint.

### Mathematical Assumptions:
1. Total estimated robot mass ($M$) = $2 	ext{ kg}$
2. During locomotion, the robot dynamically shifts weight and may rely on only two legs at any given moment. Thus, the vertical force ($F$) acting on a single leg due to gravity ($g pprox 9.81 	ext{ m/s}^2$) is calculated as:
   $$F = rac{M \cdot g}{2} = rac{2 \cdot 9.81}{2} = 9.81 	ext{ N}$$
3. Total horizontal leg link length ($L$) from joint axis to tip = $10 	ext{ cm} = 0.1 	ext{ m}$

### Torque Equation ($T$):
$$T = F \cdot L$$
$$T = 9.81 	ext{ N} \cdot 0.1 	ext{ m} = 0.981 	ext{ N}\cdot	ext{m}$$

### Conversion to Market Standards ($	ext{kg}\cdot	ext{cm}$):
Using the conversion factor $1 	ext{ N}\cdot	ext{m} pprox 10.2 	ext{ kg}\cdot	ext{cm}$:
$$T pprox 0.981 \cdot 10.2 pprox 10 	ext{ kg}\cdot	ext{cm}$$

### ⚠️ Design & Safety Factor
In robotic engineering, a safety factor ($SF$) of **1.5 to 2.0** must be introduced to accommodate unexpected dynamic impact forces, shifting loads, and inertial resistance. 
$$	ext{Target Torque} = T 	imes SF = 10 	ext{ kg}\cdot	ext{cm} 	imes 1.5 = 15 	ext{ kg}\cdot	ext{cm}$$

* **Design Recommendation:** Since the MG996R provides a stall torque of $11 	ext{ kg}\cdot	ext{cm}$, the total mass of the final assembly must be constrained to under $1.2 	ext{ kg}$ to operate safely within limits, or the workspace of the legs must be algorithmically limited to avoid full horizontal extension.

---

## 5. Stability & Center of Gravity (CoG)
* **Center of Gravity (CoG):** The mass distribution is symmetrical, keeping the CoG geometrically centered inside the structural frame and as low to the ground as possible.
* **Support Polygon:** When resting on all four feet, the contact patches create a rectangular footprint. The system remains **statically stable** as long as the vertical downward projection of the CoG remains bounded strictly **within** this active support polygon.

---

## 6. Proposed Gait Planning
The primary walking mechanism proposed for this 2 DoF architecture is the **Static Crawl Gait**. This represents the most reliable, error-tolerant locomotion strategy for an initial prototype:

1. **Shift Phase:** The robot smoothly shifts its trunk/body weight to ensure the CoG moves well within the triangle formed by three grounded legs.
2. **Swing Phase:** The unweighted fourth leg is lifted and swung forward.
3. **Plant Phase:** The leg establishes contact with the ground, creating a new support polygon boundary.
4. **Repeat:** The sequence cycles through all four legs sequentially.

---

## 7. Anticipated Mechanical Challenges & Mitigations

| Challenge | Failure Mode / Impact | Engineering Mitigation |
| :--- | :--- | :--- |
| **Gear Backlash** | Internal clearances in economy servo gearboxes cause leg jitter and positional drifting. | Keep physical leg links short to limit lever-arm error magnification; use high-quality metal bushings. |
| **Foot Slippage** | Rigid 3D-printed filaments (PLA/ABS) exhibit low friction coefficients on smooth surfaces. | Add high-grip rubber pads, silicone coatings, or flexible TPU-printed traction boots to foot tips. |
| **Voltage & Current Drops** | Concurrent actuation of 8 high-current servos induces brownouts and resets the microcontroller. | Implement isolated power rails using separate battery sources for logic and actuation, joining only at a common Ground (GND). |

---

## 🛠️ Getting Started & Next Steps
1. **CAD Modeling:** Translate these dimensional constraints into a basic 3D assembly model (Fusion 360 / SolidWorks).
2. **Simulation:** Verify inverse kinematics algorithms using a simplified MATLAB or Python rigid body tree environment.
3. **Prototyping:** 3D print structural plates and assemble the primary leg links with the selected MG996R actuators.
