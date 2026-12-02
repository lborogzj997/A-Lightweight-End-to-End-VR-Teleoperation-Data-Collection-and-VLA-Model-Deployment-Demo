# 🤖 Dual/Single-Arm/ VR Teleoperation & VLA Pipeline

> **Full-stack dual-arm VR teleoperation, data collection, and VLA deployment pipeline powered by [LeRobot](https://github.com/huggingface/lerobot).**

This project is a hands-on exploration of **Vision-Language-Action (VLA)** architectures for dual-arm manipulation. It features a **custom Unity VR app**, a controller powered by Pinocchio**, and a lightweight **ACT** policy deployment pipeline via LeRobot.

---

## ✨ Features

- **Custom Unity VR App**: Self-developed VR teleoperation interface for intuitive, low-latency 7-DoF spatial control.
- **Pinocchio Kinematics Engine**: Custom dual-arm robot controller providing linear Cartesian trajectory planning and kinematics resolution via [Pinocchio](https://github.com/stack-of-tasks/pinocchio).
- **LeRobot Ecosystem**: Native integration with Hugging Face LeRobot for standardized dataset logging, training, and policy evaluation.
- **Lightweight ACT Baseline**: Fast, closed-loop policy deployment for initial validation before scaling to larger VLA models.

---

## Demos & Interface

### 🖥️ Interface

<table>
  <tr>
    <td align="center" valign="top">
      <h4>Custom Unity VR App</h4>
      <video src="https://github.com/user-attachments/assets/23806e4e-4318-4ccd-b5cc-56ed6c962815" controls width="100%"></video>
      <br>
      <em>Self-developed Unity VR interface for robot teleoperation.</em>
    </td>
  </tr>
</table>

---

### 🎮 Teleoperation

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <h4>ACT Pipeline</h4>
      <video src="https://github.com/user-attachments/assets/51f2aae1-5020-4cb8-a740-58e5d098d9fb" controls width="100%"></video>
      <br>
      <em>ACT-based teleoperation and autonomous closed-loop execution.</em>
    </td>


<td width="50%" align="center" valign="top">
  <h4>VR Teleoperation with ipe Dexterous Hand</h4>
  <video src="https://github.com/user-attachments/assets/466b5b3f-fb6b-44b4-b460-32eab130e0b3" controls width="100%"></video>
  <br>
  <em>Real-time VR teleoperation with a dexterous hand.</em>
</td>


  </tr>
</table>

---

### 🤖 Single-Arm Demos

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <h4>Clean Up the Desk</h4>
      <video src="https://github.com/user-attachments/assets/37463f66-bac5-41e2-9261-6ca977a9c7ed" controls width="100%"></video>
      <br>
      <em>Put the tape and pen into the box autonomously.</em>
    </td>


<td width="50%" align="center" valign="top">
  <h4>Stack Cups</h4>
  <video src="https://github.com/user-attachments/assets/81f5cf1b-6629-4d63-b849-6b43d33c7934" controls width="100%"></video>
  <br>
  <em>Stack cups using two green cups as the base.</em>
</td>


  </tr>

  <tr>
    <td width="50%" align="center" valign="top">
      <h4>Open Palm, Sweet Reward</h4>
      <video src="https://github.com/user-attachments/assets/9b941a49-ef0a-47e7-8336-899963322102" controls width="100%"></video>
      <br>
      <em>Dispenses candy only when an open hand is detected.</em>
    </td>

<td width="50%" align="center" valign="top">
  <h4>No Tea, No Pour</h4>
  <video src="https://github.com/user-attachments/assets/de633dc3-6b98-47e5-beb4-4c2819de2a71" controls width="100%"></video>
  <br>
  <em>Pours only when tea is detected in the pot.</em>
</td>


  </tr>


   </tr>


<tr>
  <td width="50%" align="center" valign="top">
    <h4>6-DoF Arm: Red Cylinder Pick & Place</h4>
    <video src="https://github.com/user-attachments/assets/d214b1cd-b3a3-4877-8ae6-b0b47ba99d10" controls width="100%"></video>
    <br>
    <em>Highly reliable single-arm grasping of a red cylinder, achieving near-100% success over repeated trials.</em>
  </td>

<td width="50%" align="center" valign="top">
    <h4>ACT-Based Beverage Delivery</h4>
    <video src="https://github.com/user-attachments/assets/fd6a1cdc-e5a9-462d-905a-59a0906311b1" controls width="100%"></video>
    <br>
    <em>Autonomous beverage grasping and delivery powered by the ACT policy.</em>
  </td>
  
</table>

---

### 🤝 Dual-Arm Demos

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <h4>Scoop Coffee Powder into a Cup</h4>
      <video src="https://github.com/user-attachments/assets/ba694849-5d62-4717-ab1f-89af529b281c" controls width="100%"></video>
      <br>
      <em>Dual-arm manipulation for scooping coffee powder into a cup.</em>
    </td>
  </tr>
</table>






