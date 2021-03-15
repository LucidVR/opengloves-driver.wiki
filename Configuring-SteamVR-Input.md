This driver works by using SteamVR controller inputs (including skeletal input).
These are configured in the lucidgloves_profile.json file.
Included in this input configuration is 
* Left/Right Skeleton
* Pose (Controller Position)
* 1 joystick per hand
* System button
* A button
* Grab button/gesture
* Trigger values for each of the fingers
* Haptic outputs
  
If you change the driver to add more inputs, you will need to configure them in the lucidgloves_profile.json.

*We will be publishing default bindings for SteamVR games, feel free to contribute.*  
Not all games will map the inputs automatically, so you may need to bind them manually. You may already have done this with other controllers.  
1. Open SteamVR settings > Controllers > Show Old Binding UI  
![Show Old Binding UI](https://cdn.discordapp.com/attachments/790676300552994826/821057368728141864/unknown.png)  
Alternatively, open [this link](http://127.0.0.1:27062/dashboard/controllerbinding.html) on a browser with SteamVR on.

2. Click the game you want to configure.
![Click the game you want to configure](https://cdn.discordapp.com/attachments/790676300552994826/821056537149309008/unknown.png)

3. Click this box (may say a different device name) and select "Lucidgloves".
![Click this box](https://cdn.discordapp.com/attachments/790676300552994826/821058562569797692/unknown.png)

4. Click to create a new binding or edit an existing one.  
![Edit](https://cdn.discordapp.com/attachments/790676300552994826/821059178520379512/unknown.png)

5. If mirror mode is on, make sure to turn it off.

6. Select to the write folder and bind the action poses and the skeleton inputs.
![Skeleton and Pose](https://cdn.discordapp.com/attachments/790676300552994826/821059991037280327/unknown.png)

7. Bind the button and joystick inputs on the left and right.
![Button binding](https://cdn.discordapp.com/attachments/790676300552994826/821060279550738482/unknown.png)

Notes:
* Some games will require a grab + pinch button (the glove firmware can simulate this by closing your hand), while others will just use skeleton input for grabbing.
* You can use the trigger inputs from the fingers to create your own basic gestures by using "Set Analog Action".