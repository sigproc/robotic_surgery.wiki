# Display the robot arm model

```console
$ make gui_launch LAUNCH='display_arm.launch'
```
Starts a GUI session and suto uses roslaunch to load rviz with the robot arm model and with a joint state publisher node to allow each joint to be manipulated. Good for a quick demo of the arm.