You will need to customize the driver config to make it work with your hardware. 
This configuration located in the default.vrsettings file, which is written in JSON syntax.

Current parameters:
* `Enable` : whether the driver should be enabled.
* `protocol`: which communication protocol should be used.
  - 0: Serial Communication over USB.
  - 1: Bluetooth LE (Not supported yet)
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