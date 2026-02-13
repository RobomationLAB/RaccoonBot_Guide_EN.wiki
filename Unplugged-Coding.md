#### Contents of This Document

[Unplugged Mode](#unplugged-mode)
<br>
[Teaching & Playback](#teaching--playback)
<br>
[Load Saved Motions from Internal Memory](#load-saved-motions-from-internal-memory)
<br>
[Auto Leveling Function](#auto-leveling-function)
<br>
<br>



<br>

# Unplugged Mode
Without complex coding, the Teaching & Playback feature allows users to learn and experience the sophisticated operation principles of the robotic arm easily by performing various missions.<br>
RaccoonBot is not limited to simply moving objects. By integrating with peripheral devices such as a conveyor, it enables the implementation of real factory automation systems and realistically reproduces industrial processes.<br>
In addition, by utilizing the automatic horizontal/vertical maintaining function of the End-Effector, users from beginners to experts can operate it intuitively and engage in creative robotic application learning.<br>
<br>

## Getting Started with Unplugged Mode
### How to Use RaccoonBot in Unplugged Mode<br>
1. **When saving a new motion from the beginning:**<br> In Standby state, press the **TEACH button** to save a new joint angle.<br>
After saving is completed, RaccoonBot automatically enters Unplugged Mode.<br><br>

2. **When appending a new motion to an existing motion saved in internal memory:**<br> In Standby state, press the **PLAY button** to play the [motion saved in internal memory](#load-saved-motions-from-internal-memory). <br> After playback is completed, RaccoonBot automatically switches to Unplugged Mode.

When Unplugged Mode operates normally, the **Mode LED and Joint LED** turn green as shown in the figure below.

<img  src="https://github.com/user-attachments/assets/53bd852b-d2fb-429c-b71d-4259a4e44362" width="35%" height="35%" >

<br> <br>


# Teaching & Playback

The Teaching & Playback function allows users to directly teach RaccoonBot motions (Teaching) and replay the saved motions exactly as recorded (Playback).<br>
Users can use the **TEACH button** to save the position and posture of each joint step by step,  
and then press the **PLAY button** to replay the saved motions in sequence.<br>
Through this function, robot movements can be easily taught without complex programming,  
and repetitive tasks or educational exercises can be performed conveniently.<br>

## Teaching

When the **TEACH button** is pressed on RaccoonBot, the current posture and state of the robot at that moment are saved.<br>
This saved information is used to accurately reproduce the same motion during Playback.<br>
In addition, the End-Effector and Peripheral Devices can also learn and replay their operation states through the Teaching function.<br>

RaccoonBot can save up to **250 motions**, and different functions are performed depending on the input method of the **TEACH button**.<br>
If the maximum limit (250) is exceeded, a notification sound is generated to indicate that the storage limit has been reached.<br>
When the **TEACH button** is pressed, the Joint LED blinks purple once and a buzzer sound is generated.<br>

| Input Method | Description | Notes |
|:-----------|:------|:-----------|
| **Click (Click)** | Press the button briefly once to save the current angle (position) of each joint. | |
| **Double Click (Double Click)** | Press the button quickly twice to save the current joint angles, just like a single click, and toggle the gripper On/Off state simultaneously. | Starts from gripper Off |
| **Long Click (Long Click)** | Press and hold the button to save the current joint angles, just like a single click, and set the waiting time before the robot moves to the next motion according to the duration pressed.<br>The Joint LED and buzzer blink at 1-second intervals to indicate the waiting time. | |

> ⚙️ **Note:**<br>The operation state of Peripheral Devices is also saved together in all input methods.<br>
> Each button input is counted as one of the maximum 250 savable actions.
 
<img src="https://github.com/user-attachments/assets/98eea9b6-8a93-4f02-a283-03708ce709f2"  width="30%" height="30%" >

<br>

## Playback

Press the **PLAY button** on RaccoonBot to replay the taught motions.<br>
While the taught motion is being replayed, the Joint LED blinks to indicate operation.<br>
Different functions are performed depending on the input method of the **PLAY button**.<br>
To stop the motion during playback, press the **PLAY button** again.<br>
Playback of taught motions always starts from the **Home position**.<br>
When playback is completed, the robot returns to the HOME position.<br>

| Input Method | Description | Notes |
|:-----------|:------|:-----------|
| **Click (Click)** | Press the button briefly once to replay the taught motions.<br>Press the PLAY button again during playback to stop the motion immediately. | |
| **Double Click (Double Click)** | Press the button quickly twice to repeat the taught motions continuously. | |
| **Long Click (Long Click)** | Press and hold the button to save the currently taught motions to the internal memory of RaccoonBot.<br>During saving, the Status LED blinks orange, and a completion sound is generated when saving is finished. | |

> ⚙️ **Note:**<br>Only the most recently saved motion is retained in the internal memory of RaccoonBot.<br>
When a new motion is saved, all previously saved data is deleted, so please use with caution when saving.
 
<img src="https://github.com/user-attachments/assets/7a2ea89c-a471-4208-9254-b2e47c8f5d5a" width="40%" height="40%" >
 <br><br>

## Smart Stop

During operation in **Unplugged Mode (Teaching & Playback)**, if the robot cannot move normally due to an obstacle or external interference, RaccoonBot provides an automatic stop function (Smart Stop).<br>
This function operates only in Unplugged Mode, and in **Plugged Mode**, the safety stop function is disabled to allow various user controls and experiments.<br>
Therefore, when using Plugged Mode, please use with caution to avoid mechanical collisions or overload.<br>
When the Smart Stop function is activated, the **Joint LED blinks red rapidly** and a **warning sound (Siren)** is generated.<br>
RaccoonBot stops all motor operations immediately and switches to a safe state.<br>
<br>

## Delete Motion

If an incorrect motion is saved while teaching RaccoonBot using the **TEACH button**, the **DELETE button** can be used to delete saved motions.<br>
Press the DELETE button briefly once to delete the most recently saved motion.<br>
Press and hold the DELETE button to delete all saved motions.<br>
When a motion is deleted, a buzzer sound indicates completion.<br>

| Input Method | Description | Notes |
|:-----------|:------|:-----------|
| **Click (Click)** | Press the button briefly once to delete the most recent motion. | |
| **Long Click (Long Click)** | Press and hold the button to delete all motions.<br>During deletion, the Status LED blinks in rainbow color, and a notification sound indicates completion when finished. | |

> ⚙️ **Note:**<br>The **DELETE button** does not directly delete internal memory.<br>
Internal memory data can only be deleted by saving a new motion.<br>

<br>


## Load Saved Motions from Internal Memory

The motions taught by the user are saved in the internal memory of RaccoonBot.<br>
These motions can be loaded only in Standby state using the following procedure.<br>

### 📘 Activation Procedure

1. **Turn on the RaccoonBot.**  
   When powered on, it automatically enters Standby state.  
   (At this time, the **Mode LED** and **Joint LED** light up white.)

2. **Press the PLAY button in Standby state without pressing the TEACH button.**  
   The last taught motions saved in internal memory is automatically replayed.  
   Double-Click the **PLAY button** to repeat the motion continuously.

3. **After Playback is completed**, RaccoonBot switches to Unplugged Mode and **returns to the HOME position.**.  
   After Playback, press the **TEACH button** to add a new motion,  
   and the new motion will be saved starting from the last replayed position.

<br>

> ⚙️ **Note:**  
> If you want to teach a new motion from the beginning,<br>skip loading from internal memory and press the **TEACH button** to enter Unplugged Mode.


<img src="https://github.com/user-attachments/assets/d242a6f8-8ed2-4093-814e-ec5aa8dccbcb" width="35%" height="35%" >

<br>

## Auto Leveling Function

The **Auto Leveling Function** automatically adjusts <b>Joint 4</b> in Unplugged Mode to help users handle objects more stably.<br>
Users can maintain a balanced robot posture by controlling Joint 4 in vertical or horizontal orientations.<br>
The Auto Leveling Function can only be set when powering on RaccoonBot from a powered-off state.<br>
To switch to a different mode or function, the robot must be turned off and powered on again.<br>

### 📘 Activating the Auto Leveling Function

1. **Select the desired Auto Leveling Function of RaccoonBot.**  
   When powered on, the **Automatic Vertical / Horizontal Leveling Function** will be activated according to the selected method.

2. **Automatic Vertical Maintaining Function**  
   - With the **PLAY button** pressed, press the **POWER button** together to turn on the power.  
   → The automatic vertical maintaining function is activated.<br>
   <img src="https://github.com/user-attachments/assets/fd1808ab-1389-431c-b152-08fac0141f7d"  width="35%" height="35%" >
   <br>

3. **Automatic Horizontal Maintaining Function**  
   - With the **DELETE button** pressed, press the **POWER button** together to turn on the power.  
   → The automatic horizontal maintaining function is activated.  <br>
   <img src="https://github.com/user-attachments/assets/8f0f8c14-4812-4bc2-8108-8632bbf54f32"  width="35%" height="35%" >
   <br>

4. **Standby State**  
   When the Auto Leveling Function is activated, the **Status LED** and **Joint LED** light up yellow and wait for mode entry, just like the initial power-on standby state.  
   In this state, you can load motions from internal memory or press the **TEACH button** to enter Unplugged Mode to activate posture control.<br>
   
   <img src="https://github.com/user-attachments/assets/66dea7c4-def0-400a-b839-3ab1b37ed8ad" width="35%" height="35%" >

<br>

> ⚙️ **Note:**  
> The Auto Leveling Function is an auxiliary feature, and the posture correction response speed is relatively slow.  
> Use with caution during precise operations.
