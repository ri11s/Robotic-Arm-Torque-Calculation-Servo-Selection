# Robotic-Arm-Torque-Calculation-Servo-Selection

1. Torque Calculation

We calculated the torque needed for each joint based on the following arm structure:

| Segment             | Length (cm) | Length (m) |
|---------------------|-------------|------------|
| Segment A (base)    | 15          | 0.15       |
| Segment B (middle)  | 10          | 0.10       |
| Segment C (gripper) | 4           | 0.04       |
| Total length    | 29      | 0.29   |

Scenario 1: Lifting 1 kg

\[
Torque = Force \times Distance \quad (Force = Mass \times g = 1 \times 9.81 = 9.81 \, N)
\]

| Joint         | Distance (m) | Torque (Nm) |
|---------------|--------------|-------------|
| Base joint    | 0.29         | 2.85        |
| Middle joint  | 0.14         | 1.37        |
| End joint     | 0.04         | 0.39        |


Scenario 2: Lifting 2 kg

| Joint         | Distance (m) | Torque (Nm) |
|---------------|--------------|-------------|
| Base joint    | 0.29         | 5.69        |
| Middle joint  | 0.14         | 2.75        |
| End joint     | 0.04         | 0.78        |


2. Servo Motor Selection

Servo motors were selected based on the calculated torque values. Below are the selected models and buying links:

| Joint         | Required Torque | Suggested Servo Motor      | Torque (Nm) | Link |
|---------------|------------------|-----------------------------|-------------|------|
| Base          | ≥ 2.85 Nm        | MG996R (metal gear)         | ~9.4 kg·cm ≈ 0.92 Nm (Not enough for 2kg) | [MG996R on Amazon](https://www.amazon.com/dp/B07CZW5Y6V) |
| Base (Alt)    | ≥ 5.69 Nm        | DS3218 20KG Servo           | ~20 kg·cm ≈ 2.0 Nm | [DS3218 on Amazon](https://www.amazon.com/dp/B0751B4P26) |
| Middle        | ≥ 1.37 Nm        | MG995 or MG996R             | ~0.92 Nm    | Same as above |
| End           | ≥ 0.39 Nm        | SG90 or MG90S               | ~0.18–0.50 Nm | [MG90S on Amazon](https://www.amazon.com/dp/B07BDDWVZK) |

> Note: To lift 2kg, use high-torque digital servos like DS3218 or stronger.


 3. Challenges & Solutions

Challenges:
- Higher torque motors are:
  - More expensive
  - Heavier
  - Power-hungry
- System may become unstable due to extra weight or motor limitations.

Solutions:
- Use gear reduction to multiply torque.
- Shorten the arm length to reduce required torque.
- Use lightweight materials for arm and gripper.
- Distribute load across multiple arms or supports.


 Author Instructions

- Edit this file with your final servo model choices.
- Update links to match your preferred store (AliExpress, Amazon, etc).
- Add wiring diagrams or connection tables if needed
