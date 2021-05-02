Configuring the driver is a necessary requirement to getting the glove to work. This configuration file is located in `lucidgloves/resources/settings/default.vrsettings` and provides configuration options for customising the behaviour of the driver.

You will almost certainly need to configure the serial port the device is configured to be using, but other configuration options are available if needed and the list of available options are below:

Current parameters:
* `Enable` : whether the driver should be enabled.
* `protocol`: which communication protocol should be used.
  - 0: Serial Communication over USB.
* `serial_left_port`: The serial port that your left hand arduino is connected to.
  - Example: `"serial_left_port": "\\\\.\\COM6"`
* `serial_right_port`: The serial port that your right hand arduino is connected to.
* `x_offset`: Where your hand is in relation to the controller in the x-dimension
* `y_offset`: Where your hand is in relation to the controller in the y-dimension
* `z_offset`: Where your hand is in relation to the controller in the z-dimension
* `pose_offset`: The time offset (0 for real-time), for future/past prediction
* `x_offset_degrees` The angle offset of your hand in relation to the controller in the x-dimension
* `y_offset_degrees` The angle offset of your hand in relation to the controller in the y-dimension
* `y_offset_degrees` The angle offset of your hand in relation to the controller in the z-dimension
* `left_flipped_x` if the angle *and position* offset in the x-axis should be flipped for the left hand
* `left_flipped_y` if the angle offset in the y-axis should be flipped for the left hand
* `left_flipped_z` if the angle offset in the z-axis should be flipped for the left hand

## Note to Vive Users!
Vive wands behave differently to other controllers, and so need to (temporarily) be configured slightly differently, by overriding the ids for what to track

* First install the driver and launch SteamVR. You'll notice there are two new controllers which are greyed out
* In the configuration, set `controller_override` to `true`.
  * To find the ids for the controllers, count upwards from 0 (including the headset) in the devices list in the SteamVR app.  
![explanation](https://cdn.discordapp.com/attachments/790676300552994826/838472817124835369/Inkedunknown_LI.jpg)
  * Set `controller_override_left` and `controller_override_right` to the ids. (For example, they might be 5 & 6 as shown in the image above, but they can vary).
* Saving and restarting SteamVR should colour the controllers and the gloves should now be tracking with the controllers.

