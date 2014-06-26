# Display the robot arm model

```console
$ make gui_launch LAUNCH='display_arm.launch'
```
Starts a GUI session and suto uses roslaunch to load rviz with the robot arm model and with a joint state publisher node to allow each joint to be manipulated. Good for a quick demo of the arm.

# Full-screen GUI session

Be default the GUI session is run inside a window. You can make the session fullscreen by adding an option to [Xephyr](https://en.wikipedia.org/wiki/Xephyr):

```console
$ make gui XEPHYR_OPTS="-fullscreen"
```
This also works with [gui_launch](Makefile#gui_launch). Use "Ctrl-Shift" to grab the keyboard inside the session so that, for example, Alt-Tab works as you'd expect.