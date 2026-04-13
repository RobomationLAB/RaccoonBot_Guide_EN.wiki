#### Contents of This Document

[Installation](#raccoonbot-installation)
<br>
[Modes and States](#modes-and-states)
<br>
[Interface](#interface)
<br>
[Button Input](#button-input)
<br>
[Display Devices](#display-devices-led)
<br>
[End-Effector](#end-effector)
<br>
[Peripheral Devices](#peripheral-devices)
<br>
[Home Position](#home-position)
<br>
[Charging](#charging)
<br>
<br>


<br>

# RaccoonBot Installation


### “RaccoonBot” is provided with all components fully assembled.
After taking the product from the packaging box and turning on the power, it immediately enters the standby state and is ready for use.<br>
Unplugged Coding can be used immediately, and Plugged Coding is used by connecting via the **Mini Dongle+**.<br><br>


<img src="https://github.com/user-attachments/assets/4276d1db-2dc5-4beb-80e1-3320c150061a" width="60%" height="60%" >
<br><br><br>

# Modes and States

RaccoonBot has an initial standby state and two operating modes.<br>
The operating modes are divided into Coding Mode and Unplugged Mode.<br>

1. Standby State<br>
When the power is turned on for the first time, RaccoonBot enters the standby state (Standby Status).<br>
This state is the default ready state in which no specific operating mode has been selected.<br>
In addition, when the Teach button is pressed in the standby state, the robot automatically switches to Unplugged Mode, allowing learning and control to begin immediately without any additional setup process.<br>
That is, RaccoonBot can be used conveniently without performing special procedures for mode switching.<br>
In the standby state, previously saved motions can be played back, and new motions can be added and saved.<br>
Of course, it is also possible to directly record and save new motions from the beginning.<br>

2. Coding Mode<br>
By connecting to the Mini Dongle+, users can directly control RaccoonBot through coding.  
Coding can be performed using the [RobomationLAB](https://robomationlab.com/), Scratch, and Python environments, and users can quickly and intuitively learn how to use the robot through various examples and practice materials provided by RobomationLAB.
In addition, learning is supported from basic to advanced levels, ranging from artificial intelligence (AI) education to kinematics and inverse kinematics analysis.<br>

3. Unplugged Mode<br>
Without complex coding, the Teaching & Playback feature allows users to learn and experience the sophisticated operation principles of the robotic arm easily by performing various missions.<br>
RaccoonBot is not limited to simply moving objects. By integrating with peripheral devices such as conveyors, it enables the implementation of real factory automation systems and vividly reproduces industrial processes.<br>
In addition, by utilizing the automatic horizontal and vertical maintaining function of the End-Effector, users from beginners to experts can operate the robot intuitively and engage in creative robot application learning.<br><br><br>





# Interface
RaccoonBot connects via Bluetooth 5.0, and the functions and interfaces of each component can be identified in the figure below.
<br><br>
<img src="https://github.com/user-attachments/assets/c5d5d552-a89e-491f-9ef8-12cfe0fbc29e" width="80%" height="80%" >

| No. | Name | Description           |
|:----|:------   |:----------------------|
|1 | PLAY Button | Play/Stop taught motions<br>Save taught motions to the robot |
|2 | POWER Button | Power on/off<br>Stop all motions and move to the home position |
|3 | DELETE Button | Delete the most recently taught motion<br>Delete all taught motions |
|4 | Status LED | Indicates operation status |
|5 | Mode LED | Indicates operation mode |
|6 | Charging LED | Indicates charging and battery status |
|7 | Peripheral Port | Connection port for peripheral devices (e.g., conveyor) |
|8 | Charging Port | USB charging port |
|9 | Reset Switch | Power reset switch |
|10 | TEACH Button | Save joint angles<br>Save motions with gripper open/close<br>Add waiting time during motion |
|11 | End-Effector Mount | Connect End-Effectors (e.g., finger gripper) |
|12 | Joint LED | Indicates joint status |
|13 | Gripper Connector | Connects to RaccoonBot |
|14 | Clamping Knob | Fixes the End-Effector |


<br><br>


# Button Input

RaccoonBot has four buttons: Power, Play, Delete, and Teach.<br>
In Unplugged Mode, each button performs its own specific function.<br>
In Coding Mode, the buttons can be used as event input devices, allowing users to directly control robot motions or conduct learning processes.<br>
Button input operates in three ways: Click, Double Click, and Long Click.<br>


<img src="https://github.com/user-attachments/assets/7a2ea89c-a471-4208-9254-b2e47c8f5d5a" width="50%" height="50%" />

## 1. Power Button
| Input Type | Function Description | Notes |
|:----------|:---------------------|:------|
| Click | Turn on RaccoonBot | When the power is off |
| Click | Stop all motions and move to Home | When the power is on |
| Double Click | Disabled | |
| Long Click | Turn off RaccoonBot | |

## 2. Play Button
| Input Type | Function Description | Notes |
|:----------|:---------------------|:------|
| Click | Play / stop taught motions | Playback |
| Double Click | Repeat taught motions continuously | Playback |
| Long Click | Save taught motions to internal memory of RaccoonBot | |

## 3. Delete Button
| Input Type | Function Description | Notes |
|:----------|:---------------------|:------|
| Click | Delete the most recently taught motion | |
| Double Click | Disabled | |
| Long Click | Delete all taught motions | |


<br>
<img src="https://github.com/user-attachments/assets/98eea9b6-8a93-4f02-a283-03708ce709f2"  width="30%" height="30%" />

## 4. Teach Button
| Input Type | Function Description | Notes |
|:----------|:---------------------|:------|
| Click | Save joint angles | Teaching |
| Double Click | Save the motion along with opening/closing the gripper| |
| Long Click | Add waiting time during motion** | |


** This is used to pause the robotic arm for a certain amount of time before it moves on to the next action during the Teaching process.<br>
While holding down the Teach button, the joint LED and the buzzer blink (beep) together once per second, and the waiting time is added (counted).



<br><br>
# Display Devices (LED)

RaccoonBot has Mode, Status, and Joint LEDs, and each LED indicates the current operating state of the robot.<br>
RaccoonBot also has a Charging LED, which indicates the charging status and battery status.<br><br>
<img src="https://github.com/user-attachments/assets/549a7bac-64b5-4f3c-a2ff-f980c9390108" width="45%" height="45%" >
<br>


## 1. Status LED Operation Indicators

| LED Color | LED Operation | Description |
|:----------|:--------------|:------------|
| ⬛ Off | Off | Standby state |
| 🟢 Green | On | Executing taught motions |
| 🟢 Green | Blinking | Repeating taught motions |
| 🔵 Blue | On | Bluetooth connection completed (standby)** |
| 🔵 Blue | Blinking | Bluetooth communication in progress |
| 🟠 Orange | On | Robotic arm moving to Home |
| 🟠 Orange | Blinking | Saving taught data |
| 🌈 Rainbow | Blinking | Deleting saved data |
| 🔴 Red | Blinking | Inspection required |

  
** The Bluetooth connection completed (standby) state indicates that RaccoonBot and the Mini Dongle+ are paired, but Bluetooth communication has not yet started.<br>
In this state, actual communication is not performed and it does not affect the basic operation of the robot.
<br><br>

## 2. Mode LED Operation Indicators

| LED Color | LED Operation | Description |
|:----------|:--------------|:------------|
| ⚪ White | On | Standby state |
| 🟢 Green | On | Unplugged Mode |
| 🟡 Yellow | On | Automatic horizontal/vertical maintaining function enabled in Unplugged Mode |
| 🔵 Blue | On | Coding Mode |
| 🔴 Red | Blinking | Inspection required |


<br>

 <img src="https://github.com/user-attachments/assets/f51b3e0a-d46c-4c33-8cfe-8403fbc2a7ed"  width="50%" height="50%" >
<br>

## 3. Joint LED Operation Indicators

| LED Color | LED Operation | Description |
|:----------|:--------------|:------------|
| ⚪ White | On | Standby state |
| 🟣 Purple | Turns on once | Teach button pressed / Save Joint angle |
| 🟢 Green | On | Unplugged Mode |
| 🟢 Green | Blinking | Robotic arm operating in Unplugged Mode |
| 🟡 Yellow | On | Automatic horizontal/vertical maintaining function enabled in Unplugged Mode |
| 🟡 Yellow | Blinking | Robotic arm operating with the automatic horizontal/vertical maintaining function in Unplugged Mode |
| 🔵 Blue | On | Coding Mode |
| 🔵 Blue | Blinking | Robotic arm operating in Coding Mode |
| 🔴 Red | Fast blinking | Obstacle detected |
| 🔴 Red | Slow blinking | Battery empty |




<br><br>
# End-Effector

RaccoonBot is planned to sequentially provide various types of grippers.<br>
This section explains how to install the finger gripper, which is included as a basic component.
<br>

## Step 1. Gripper Installation
  
RaccoonBot allows the gripper to be replaced according to different working environments.<br>
When attaching the gripper, align it correctly with the End-Effector Mount as shown in the figure below.<br>
To remove the gripper, turn the Clamping Knob counterclockwise to detach it.<br>
When installing a new gripper, attach it to the End-Effector Mount and then turn it clockwise to secure it firmly.<br>
Be sure to fasten it tightly without any looseness to ensure stable robot operation.
<br><br>


 <img src="https://github.com/user-attachments/assets/5093c9ab-9aad-41e4-a229-08794c039c13" width="40%" height="40%" >
<br>


## Step 2. Gripper Cable Connection

The gripper of RaccoonBot must be connected to the End-Effector Mount and the Gripper Connector using the dedicated Connection Cable.<br>
At this time, please make sure to align the connector orientation correctly before attaching it properly.<br>
When disconnecting the cable, do not pull it forcefully; hold the connector part and disconnect it slowly.<br>
Applying excessive force may damage the cable or the connector.<br>
⚠️ Caution: The Connection Cable is a consumable item and may be damaged through repeated use. Replace it when necessary.<br>


 <img src="https://github.com/user-attachments/assets/426a6c57-d29c-44cc-b911-9272ee2b7906" width="40%" height="40%" >
<br>


<br><br>

# Peripheral Devices

RaccoonBot is planned to provide various types of peripheral devices sequentially .<br>
The first peripheral device to be provided is the conveyor. (Updated soon)
<br>

<br><br>

# Home Position

When the power of RaccoonBot is turned on, the robotic arm automatically moves to the Home position.<br>
The Home position refers to the reference posture of the robot before it begins operation.<br>
The exact angles of each joint are shown in the figure below.<br>


 <img src="https://github.com/user-attachments/assets/59d43f74-864c-42ab-a5eb-11143db1cf7f" width="50%" height="90%" >


<br><br>
# Charging

RaccoonBot can be charged via the USB-C port.<br>
A USB 5V / 3A charger is recommended, and a full charge takes approximately 3 hours.<br>
The robot can be used while charging; however, for stable operation, continuous use is recommended after charging for at least 30 minutes.<br>
The charging LED allows users to check the charging status and remaining battery level.<br>

⚠️ Caution:<br>
Using a fast charger (high-voltage charger) may damage the power circuit of RaccoonBot.<br>
Be sure to use a charger that complies with the USB 5V / 3A specification.<br>
If a voltage higher than 6V is supplied to the charging port, the protection circuit will activate, a buzzer sound will occur, and charging will be automatically stopped.<br>


 <img src="https://github.com/user-attachments/assets/e0d69a79-9bb7-4937-a3be-018abb76e12a" width="40%" height="40%" />

## Charging LED Operation Indicators

| LED Color | LED Operation | Charging Cable Status | Description |
|:----------|:--------------|:----------------------|:------------|
| ⬛ Off | Off | Not connected | Battery Sufficient |
| 🔴 Red | Slow blinking | Not connected | Battery Normal |
| 🔴 Red | Medium blinking | Not connected | Battery Low |
| 🔴 Red | Fast blinking | Not connected | Battery Empty |
| ⬛ Off | Off | Connected | Charging Complete |
| 🔴 Red | On | Connected | Charging in Progress |


