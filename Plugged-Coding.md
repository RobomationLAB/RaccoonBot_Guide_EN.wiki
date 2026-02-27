#### Contents of This Document
  
[RobomationLAB](#robomationlab)
<br>
[BLE Connection](#ble-connection)
<br>
[Using Block Composer](#using-block-composer)
<br>
[Block Composer RaccoonBot Examples](#block-composer-raccoonbot-examples)
<br>
[RaccoonBot Joystick APP](#raccoonbot-joystick-app)
<br>
[RaccoonBot Update](#raccoonbot-update)
<br>

<br><br>

# RobomationLAB
  
### [RobomationLAB](https://robomationlab.com/) provides integrated authoring environment based on Chrome web browser. <br>
It utilizes the 'Roboid model', which abstracts robot hardware into software, enabling real-time control of our robots through code interpretation and execution.<br>
In addition, optimized interfaces and various example contents allow more efficient and intuitive coding education in the educational field.
<br>


## Block Composer

### [Block Composer](https://robomationlab.com/BlockComposer/) is a tool that allows users to easily and quickly control our robots through block coding and learn the fundamentals of robot control.
- Optimized authoring environment for Physical Computing  
- Easy Coding for beginners using Drag & Drop blocks  
- Learning Environment without syntax errors from basic concepts  
- Automatic Conversion to JavaScript and Python script code  
- Provides predefined function blocks and various hands-on examples for each robot  
- Real-time result verification through code execution  
- Improves problem-solving skills and creativity through block combinations  
- Provides optimized feedback through AI-based script code analysis  

<br>

## Script Composer (Coming Soon)

### Script Composer is a tool that allows users to easily and quickly control company robots through script coding and learn the fundamentals of robot control and coding.
- Provides both JavaScript and Python editors  
- Supports Auto-Completion and Code Insertion features for each language  
- Provides various hands-on example codes for each robot  
- Real-time result verification through code execution  
- Provides optimized feedback through AI-based script code analysis  

<br>

## Program Main Features
- Based on the Chrome web browser, allowing use without OS (Operating System) restrictions.
- Controls robots directly through Mini Dongle+ using Web Serial Communication.
- Supports simultaneous connection and control of multiple robots without limitation on type or number.

<br><br>


# BLE Connection

This section explains how to connect RaccoonBot and Mini Dongle+ via BLE in the Block Composer program.  <br>
<br>

## Step 1. Connect Dongle
   
Prepare one <b>RaccoonBot</b> and one <b>Mini Dongle+</b> to connect to Block Composer.  
After connecting Mini Dongle+ to the PC, place RaccoonBot nearby. The Status LED of RaccoonBot turns blue, and RaccoonBot and Mini Dongle+ will automatically pair.  
When pairing is successfully completed, the **Mini Dongle+ LED** turns blue or blinks rapidly.  

However, to use RaccoonBot and Mini Dongle+ in Block Composer,  
you must grant permission to Mini Dongle+ in the Chrome web browser.

You can grant web serial port permission for Mini Dongle+ as follows.<br>

1. Click the **Dongle** button in the top menu.  
<img src="https://github.com/user-attachments/assets/f8f26afe-60fd-4f99-895a-a10cdbc4fd69" width="80%"><br>
<br>
2. From the list that appears on the screen, select the Mini Dongle+ you want to connect to, and click the <span style="color:cyan;">Connect</span> button.<br>
<img src="https://github.com/user-attachments/assets/2af58c74-fe75-4b34-bcc7-99eff4f77c01" width="40%"><br>
<br>
3. The screen refreshes, and you can now connect and use RaccoonBot and Mini Dongle+ in Block Composer.<br>
<br>

## Step 2. Verify Dongle Connection

You can check the dongle connection status in the three locations shown in the figure below.  
When the dongle is connected, a **Serial Port** icon appears in the browser tab, and a green indicator lights up in the lower-left icon.  
You can also check the connection status in the **Connections** panel on the right side of the screen.  
Once the dongle is connected, it will reconnect automatically without needing to search again.  

<img src="https://github.com/user-attachments/assets/b0048794-51bf-4374-85ec-b065ce8f34ef"  width="80%"><br>
<br>

If the dongle is already connected to another program when accessing Block Composer, the connection will fail.  
Disconnect the dongle from that program and try connecting again in Block Composer.  

<img src="https://github.com/user-attachments/assets/be0036e0-adb1-402c-8b10-ddc771819df4" width="80%"><br>
<br>

## Step 3. Connect RaccoonBot
   
To control a robot in Block Composer, you must add the **robot blocks** to the program.  
Follow the steps below to add RaccoonBot blocks.<br>
  
1. Click the **Robot** button in the top menu.<br>
<img src="https://github.com/user-attachments/assets/78aa151f-5cc5-45ab-89e4-0882d6e1dcfc" width="80%"><br>
<br>
2. Select **RaccoonBot** from the list and click the **Add** button.<br>
<img src="https://github.com/user-attachments/assets/2d8e75da-3acd-4343-83f3-2746cb01d20c" width="35%"><br>
<br>
3. The RaccoonBot blocks will be added to the **Block Palette** on the left side, and you can check the connected robot information in the **Connections** panel on the right.<br>
<img src="https://github.com/user-attachments/assets/dc51dcf2-411e-4b9c-9144-43bb4e902a4c" width="80%"><br>
<br><br>

# Using Block Composer

This section explains the basic usage required to operate Block Composer.  
<br>

## Block Coding
- Drag a desired block from the **Block Palette** and drop it into the **Coding Area**.<br> 
Blocks must be properly connected to other blocks to be reflected in the **code**.<br>
- In the **Code** panel, you can check how blocks are converted into **JavaScript** or **Python** code in real time.<br>

    <img src="https://github.com/user-attachments/assets/6922af4b-b19c-4413-89ed-7263ad967a9c" width="80%"><br>

<br>


>💡 **TIP:**<br>
> To select multiple blocks at the same time, hold down the **Shift** key and click the block.
<br>

> ⚙️ **Note:**  
> Blocks must be connected to a **Setup** or **Loop** block to be reflected in the code.<br>
Unconnected blocks will **not be executed** and will not be included in the code.<br>

<br>

## Run Code
- Click the **Run** button in the top menu to check how the code operates on the robot in real time.<br>  
- Click the Run button again or click the Coding Area to stop execution.<br>

    <img src="https://github.com/user-attachments/assets/301119ed-215c-4826-bffd-7ace66e636a2" width="80%"><br>

<br>

## File
- **New**: Clears the current code, while keeping program settings and added robots. <br> 
- **Save**: Saves the current file to local storage.<br>
- **Save As**: Saves the current file to local storage with a specified name.<br>
- **Load**: Loads a file from local storage.<br>
- **Reset**: Initializes all current work and program data.<br>

    <img src="https://github.com/user-attachments/assets/4afd5324-25a2-4f1a-9cbf-d85ed556d31b" width="80%"><br>

<br>

## Edit

- **Undo**: Cancels the last executed action. Shortcut: **Ctrl+Z**.<br>
- **Redo**: Re-executes the last canceled action. Shortcut: **Ctrl+Y**.<br>

    <img src="https://github.com/user-attachments/assets/291da1c8-f48b-47e7-905e-a22775d2b8ec" width="80%"><br>

<br>

## Settings

- **Language**: Select the language used in the program (English or Korean(한국어)).<br>
- **Dongle**: Force disconnect or reconnect the dongle to the program.<br>

    <img src="https://github.com/user-attachments/assets/ea8f6954-aa03-4ff8-a273-b9f807b45c35" width="80%"><br>

<br><br>


# Block Composer RaccoonBot Examples

Block Composer provides various hands-on examples to control RaccoonBot through block coding.  

Follow the steps below to explore the examples.  

1. Add the **RaccoonBot** robot block to the program, then click the **Example** button in the top menu.  
<br><img src="https://github.com/user-attachments/assets/8fdb2b5c-b31a-4722-adfe-681409a5c39f" width="80%"><br>

2. Select the example you want to learn from the list displayed on the screen.  
<br><img src="https://github.com/user-attachments/assets/496a6bdb-63b9-42d5-8dda-a34726b496e9" width="80%"><br>

3. The screen refreshes, and you can check the blocks of the selected example in the **Coding Area**.  
You can review explanations of the example and code in the **multi-line comment** block.  
Click the **Run** button to check how the example operates in real time.  
<br><img src="https://github.com/user-attachments/assets/9e6f2607-e730-467e-ade1-9bce749fe15e" width="80%"><br>

<br><br>


# RaccoonBot Joystick APP

**RaccoonBot** provides a dedicated mobile app that allows easy control via smartphone.  <br>
By running the app, users can freely move each joint of RaccoonBot to Pick and Place objects at desired positions or experience various motions directly.<br> 
When connected with **Peripheral Devices**, such as a conveyor, more advanced robot control practice is possible.  <br>
Through this, users can easily understand actual robot control and automation principles beyond simple manipulation experience.<br>  

The app supports both **iOS** and **Android**, and can be downloaded easily by scanning the **QR code** below.  

<img src="https://github.com/user-attachments/assets/029c10d2-8485-4e77-804a-83b86d86264f" width="50%"><br>
<br>


### Install iOS App

<img src="https://github.com/user-attachments/assets/dc48f6cd-0ee2-4d5f-a1ff-305cd8bb102d" width="40%"><br>


### Install Android App

<img src="https://github.com/user-attachments/assets/71352851-9e68-440d-9e06-0e2a4b25be76" width="40%"><br>

<br><br>


# RaccoonBot Update 

**RaccoonBot** provides a dedicated mobile app that allows easy updates of the latest firmware and features via smartphone. <br> 
The app supports both **iOS** and **Android**, and can be downloaded easily by scanning the **QR code** below. <br>
Alternatively, check the link below for detailed instructions on app installation and usage.

[Go to DFU App Guide](https://robomation.net/?page_id=17465&lang=en)
<br>


### Install iOS DFU App
<img src="https://github.com/user-attachments/assets/a570eb13-fe3e-4d26-aadc-1ddeba75f7bd" width="40%"><br>


### Install Android DFU App
<img src="https://github.com/user-attachments/assets/e310f5c2-77d7-4e4e-b512-44196bbd94f9" width="40%"><br>

<br>
