#### Contents of This Document

[Workspace](#workspace)
<br>
[Base Coordinate System](#base-coordinate-system)
<br>
[Dimensions](#dimensions)
<br>
[Specifications](#specifications)
<br>
[Troubleshooting](#troubleshooting)
<br>
<br>



<br>

# Workspace
The workspace of RaccoonBot is shown in the figures below.<br>
The workspace is measured with the default finger gripper fully closed.<br>
The workspace may vary slightly depending on whether a gripper is mounted and the type of gripper used.

<img src="https://github.com/user-attachments/assets/0d8f648b-215a-44ee-a312-46fb06ac8a1e" width="60%" height="60%" >
<img src="https://github.com/user-attachments/assets/2ccf4af6-2a99-4d52-a4e7-6768318c790b"  width="60%" height="60%" >
<br>(Distance unit: mm)
<br><br>


# Base Coordinate System
RaccoonBot operates based on the base coordinate system.<br>
The origin of the robot base coordinate system is located on the user’s work table plane, and the detailed directions are shown in the figures below.<br>

<img src="https://github.com/user-attachments/assets/f27b26c2-e0a2-4c02-8f72-ed9420e5c338" width="25%" height="25%" >
<br>
<img src="https://github.com/user-attachments/assets/a8f0f712-9abc-482b-ab34-bd6ce4593945" width="40%" height="40%" >

<br>
<img src="https://github.com/user-attachments/assets/4b753416-5203-4b3b-855e-ebd81b3df29b" width="40%" height="40%" >

<br>

<br><br>

# Dimensions
The overall dimensions of RaccoonBot are as follows.<br>
They are used as size parameters in Kinematics / Inverse Kinematics calculations, and detailed dimensions are shown in the figure below.<br>
The center position of the End-Effector may vary slightly depending on the type of gripper used.<br>
In RobomationLAB, the center position of the End-Effector is automatically compensated according to the gripper type.

<img src="https://github.com/user-attachments/assets/b963b634-e1ea-452b-9396-b89af107f760" width="60%" height="60%" >
<br>(Distance unit: mm) <br><br>
<br>

# Specifications
The main technical specifications of RaccoonBot are listed below.
<br>

## 1. Robotic Arm

| Item | Description | Details |
|:----|:------|:----------------------|
| Size | 93mm × 118mm × 180mm | W × D × H |
| Weight | 825g | Excluding gripper |
| Workspace | Radius: 240°, Distance: 295mm | Including finger gripper |
| Axes | 4-axis | |
| Degrees of Freedom | 4 DOF | DOF (Degrees of Freedom) |
| Joint Resolution | 0.0440° | |
| Encoder Resolution | 0.0879° | |
| Communication | BLE 5.0 | Supports iOS / Android devices |
| Battery | Lithium-ion | |
| Charging Voltage | 5V | USB-C charging port |
| Joint Drive | Micro-step driven stepper motor | Built-in reduction gear |
| Sound | 88-key piano sound, melody | |
| Unplugged Coding | Teaching & Playback | |
| Plugged Coding | RobomationLAB, Scratch, Python | |
| End-Effector | Finger Gripper, etc. | |
| Peripheral Devices | Conveyor, etc. | |

## 2. Axis Parameters

| Axis | Working Range | Notes |
|:----|:------|:----------------------|
| Joint 1 | -120° ~ +120° | |
| Joint 2 | -90° ~ +30° | |
| Joint 3 | -150° ~ 0° | |
| Joint 4 | -105° ~ +105° | |

<br>

> ⚠️ **Caution**  
> The specifications and features described in this document may be changed without prior notice for performance improvement or quality enhancement.

<br><br>

# Troubleshooting
The following are issues that may occur during use of RaccoonBot.  
For problems not listed or additional inquiries, please contact Customer Support.

Customer Support: ☎️ +82-1551-1651<br>
Business Hours: 10:00 AM – 5:00 PM  (Lunch: 12:00 PM – 1:00 PM)

<br>

## 1. How to Resolve Issues When RaccoonBot Does Not Power Off or Operates Abnormally
Press the reset switch using a tool such as a paper clip to forcibly turn off the power.<br>
The power will then turn back on automatically, and the robot will restart from the initial state.<br>

<img src="https://github.com/user-attachments/assets/49b7fc14-8cbb-4965-b3a5-44b329afe457"  width="45%" height="45%" ><br>

<br>

## 2. Stop RaccoonBot During Operation in Unplugged Mode and Return to the Home Position
While operating in Unplugged Mode, press the **POWER button** to stop all motions and move to the HOME position.<br>
If the robot is already stopped, press the **POWER button** to move to the HOME position.<br>


<img src="https://github.com/user-attachments/assets/7a2ea89c-a471-4208-9254-b2e47c8f5d5a"  width="45%" height="45%" >
<br><br>

## 3. If the Status LED or Mode LED blinks red (Inspection Required Mode)
If the Status LED or Mode LED blinks when RaccoonBot is powered on, this indicates an abnormal operating condition.<br>
Refer to the table below to identify the cause.<br>
If the same issue persists after pressing the reset switch and powering on again, please contact Customer Support.<br>

| Status LED | Mode LED | Description | Action |
|:----------|:------------|:------|:----|
| ⬛ Off | 🔴 Red blinking | Abnormal charging voltage | Please check that the charger output voltage is 5V. |
| 🔴 Red blinking | ⬛ Off | Internal communication error | If the same issue occurs after reset, contact Customer Support. |
| 🔴 Red blinking | 🔴 Red blinking | Data error | If the same issue occurs after reset, contact Customer Support. |
