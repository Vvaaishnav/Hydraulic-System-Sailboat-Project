# 🚢 Electro-Hydraulic Proportional Actuation System for Autonomous Sailing Vessels

<p align="center">
  <img src="https://img.shields.io/badge/Robotics-Autonomous%20Systems-blue?style=for-the-badge&logo=analytics&logoColor=white" alt="Autonomous Systems" />
  <img src="https://img.shields.io/badge/Control-Closed%20Loop-brightgreen?style=for-the-badge&logo=automation&logoColor=white" alt="Closed Loop" />
  <img src="https://img.shields.io/badge/Engineering-Fluid%20Dynamics-orange?style=for-the-badge&logo=target&logoColor=white" alt="Fluid Dynamics" />
</p>

---

## 🚀 Project Abstract & Objectives
[cite_start]Autonomous sailing vessels require highly reliable, low-power, and durable physical actuators to control steering rudders and sail-winch mechanisms under dynamic ocean loads[cite: 90]. 

[cite_start]This project introduces a **Closed-Loop Electro-Hydraulic Proportional Actuation system** designed to replace power-intensive direct electric drives[cite: 91]. [cite_start]Utilizing micro-hydraulic cylinders, the platform achieves high torque density, eliminates traditional gear backlash, and provides passive self-damping protection against sudden wave impacts[cite: 92].

> 📝 **Documentation:** [📥 Download Full Presentation Report](./4th.may.final.report.docx)

---

## 🛠️ The System Engineering Challenge

### ⚠️ Limitations of Conventional Steering Linkages
[cite_start]Traditional mechanical pulley and electric direct-drive winches suffer from severe mechanical failure modes under marine loads[cite: 109, 110]:
* [cite_start]**High Mechanical Wear:** Steel wires stretch and experience intense salt corrosion while plastic gears break down rapidly[cite: 111, 117].
* [cite_start]**Excessive Battery Drain:** Winch motors continuously draw active electrical currents to hold static rudder parameters against currents[cite: 113, 118].
* [cite_start]**Shock Vulnerability:** Massive rogue wave impacts transfer structural kinetic energy directly to electric gear teeth, stripping them outright[cite: 119].

### 💡 Core Engineering Solutions Implemented
1.  [cite_start]**Automated Steering:** Zero-backlash micro-hydraulic cylinder rig tracking micro-adjustments perfectly[cite: 103].
2.  [cite_start]**Power Draw Minimization:** A demand-driven brushless pump controller that shuts down completely during static holding loads, achieving an **88% system energy efficiency**[cite: 105, 111].
3.  [cite_start]**Mechanical Shocks Dampening:** Integrated fluid accumulators providing high-wind emergency bypass and hydraulic braking safety margins[cite: 107].

---

## 📊 Closed-Loop Physical Architecture
[cite_start]The design utilizes a **24V Brushless DC motor** combined with a high-durability marine micro-displacement pump[cite: 130].
## ⚡ Force & Proportional Flow Physics
System movement and pressure states rely on fundamental electro-hydraulic laws[cite: 148]:

* **Rudder Actuation Force:** $$F = P \cdot A$$ [cite: 149]
* **Proportional Valve Fluid Flow Rate:** $$Q = C_{d} \cdot A \cdot \sqrt{\frac{2 \cdot \Delta P}{\rho}}$$ [cite: 151]

This math guarantees steady holding torque without active engine drawing, lifting battery reliability up to **28% over standard electric winches**[cite: 111, 152].

---

## 🧬 Data-Driven Predictive Telemetry
The software layers operate on trained simulation vectors tracking trans-oceanic profiles[cite: 136]:
* **Inputs:** Wind Vector relative to bow, wave force torque profiles, cylinder oil flow rates[cite: 137, 138, 139].
* **Optimization:** Adaptive algorithm models analyze datasets to detect and mitigate **fluid cavitation risks**[cite: 142, 143]. Preemptively throttling pump speeds extends total operational machinery lifespan[cite: 144].

---
*Developed by Vaishnav R (USN: 23BTRIS049) under the guidance of Anitha Josephine J.* [cite: 84, 85, 86]
