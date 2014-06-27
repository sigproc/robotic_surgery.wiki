# Display the robot arm model

```console
$ make gui_launch LAUNCH='display_arm.launch'
```
Starts a GUI session and suto uses roslaunch to load rviz with the robot arm model and with a joint state publisher node to allow each joint to be manipulated. Good for a quick demo of the arm.

# Full-screen GUI session

Be default the GUI session is run inside a window. You can make the session fullscreen by adding an option to vncviewer:

```console
$ make gui VNC_VIEWER_OPTS="-fullscreen" GUI_SCREEN="1440x900"
```
This also works with [gui_launch](Makefile#gui_launch). Make sure to set the resolution to the right value. Press F8 to open a menu to quit VNC viewer.