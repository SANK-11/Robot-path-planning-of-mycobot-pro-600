# 🦾 Connecting MyCobot Pro 600 with its Digital Twin

## 📘 Overview
This laboratory activity focuses on connecting the **MyCobot Pro 600** with its **digital twin** to perform **robot path planning and verification**.  
The exercise involves calibrating the robot, establishing communication via socket programming, creating a digital twin environment, and executing planned trajectories between defined workspace points.

---

## 🎯 Objectives
- Complete the **homogeneous transformations** of the MyCobot Pro 600.  
- Create a **digital twin** model of the MyCobot Pro 600.  
- Program and control the robot using **socket programming**.  
- Connect and use the **AI Kit camera** for workspace visualization.  
- Plan and verify a **straight-line robot path** between two ArUco markers in the digital twin.  
- Execute and validate the **robot motion** after kinematic verification.  

---

## ⚙️ Prerequisites
- **Calibrated robot** (⚠️ *Ensure calibration before starting!*)
- **MyCobot Pro 600** hardware setup
- **Roboflow OS** with monitor, keyboard, and mouse
- **Ethernet cable** to connect the robot to your computer
- **Python 3.x** installed
- Optional: **MATLAB** for alternative control interface
- AI Kit camera and two **ArUco markers**

---

## 🧩 Step-by-Step Procedure

### 1. Homogeneous Transformations
Derive and complete the **homogeneous transformation matrices** for each joint of the MyCobot Pro 600 based on its Denavit–Hartenberg (DH) parameters.  
These transformations define the position and orientation of the robot’s end-effector in 3D space.

---

### 2. Create the Digital Twin
1. Model the MyCobot Pro 600 using your preferred robotics simulation platform (e.g., **Gazebo**, **RoboDK**, or **MATLAB Simscape Multibody**).
2. Import or define the robot’s geometry, DH parameters, and kinematic chain.
3. Verify joint limits and workspace configuration.

---

### 3. Robot Programming via Socket Connection
#### 3.1 Hardware Setup
- Connect the MyCobot Pro 600 to a **monitor, keyboard, and mouse**.
- Power on the robot and log in to **Roboflow OS** using the password:
  ```
  elephant
  ```
- Connect the robot to your **computer via Ethernet**.

#### 3.2 Network Configuration
1. On the robot interface, navigate to:
   ```
   Tools → Configuration → Network/Serial Port
   ```
2. Under the **TCP Server** section, click **Start**.

#### 3.3 Home Position
Use the **Return to Home** function to bring the robot to its initial configuration.

#### 3.4 Socket Programming
Execute the provided **Python script** to establish a TCP/IP connection between your computer and the robot:
```bash
python calibrate.py
```

- The script connects to the robot’s IP address.
- You can modify this script to send motion commands.
- Example code and connection template are provided.
- MATLAB versions of the connection scripts are also available.

> 💡 You may use any other language (e.g., C++, Java, ROS) that supports socket communication.

---

### 4. AI Kit Camera Setup
1. Connect the **AI Kit camera** to your computer.
2. Place **two ArUco markers** within the robot’s workspace.
3. Use the camera feed to detect marker positions for reference in path planning.

---

### 5. Path Planning and Verification
1. In the **digital twin**, plan a **straight-line trajectory** between the two ArUco markers.
2. Verify the robot’s kinematics and motion constraints.
3. Simulate and confirm smooth motion before real-world execution.

---

### 6. Execute the Robot Path
- Once verified, upload or stream the motion commands to the physical MyCobot Pro 600.
- Observe and record the robot’s performance.
- Compare **digital twin** and **real-world** trajectories for consistency.

---

## 🧠 Learning Outcomes
- Understanding of **homogeneous transformations** and robotic kinematics.
- Ability to create and use a **digital twin** for path verification.
- Hands-on experience with **socket programming** and real-time robot control.
- Integration of **vision systems** (AI Kit) for workspace calibration.

---

