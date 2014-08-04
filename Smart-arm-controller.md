# Overview

ROS separates specifying the positions of joints, commanding the hardware servos to move to those positions and reporting the current join positions into separate steps. This is to allow different packages to deal with different jobs.

# The AX-18 actuators

## Hardware

The AX-18 actuators (aka "servos") we use are remarkably sophisticated. They accept commands over a three-wire (power-signal-ground) serial bus and report their status back along the same connection. Many servos may sit on the same bus and each is assigned a unique id. For connection to the host computer a USB-to-serial adaptor is used which appears as a normal serial device on the computer. The set up for a single servo is illustrated below. **IMPORTANT: READ THE NOTE LATER IN THIS PAGE ABOUT GROUNDING.**

![](img/IMG_20140730_101707.jpg)

The actuators can be daisy-chained together along a single bus. Note that the left port is *always* input (or "upstream") and the right port is *always* output (or "downstream").

![](img/IMG_20140730_105858.jpg)

The power supply we use for the arm unfortunately does not have ground connected to the same ground as the USB ground. The upshot of this is that the two connector housings in the picture below **MUST** be touching. Currently I use some elastic band and duct tape to achieve this but a nicer solution could be found.

![](img/IMG_20140731_164137.jpg)

## Software

ROS has a [dynamixel_controllers](http://wiki.ros.org/dynamixel_controllers) package designed to control the servos. The role of this package is to listen on a ROS topic for joint angles and command the AX-18 actuators accordingly. Additionally, the package publishes the state of joints to a different topic.

To see how this works, look at the ``launch/smart_arm.launch`` and ``config/smart_arm.yaml`` files in the ``smart_arm_controller`` package.

The ``config/smart_arm.yaml`` configuration file provides information about which joints correspond to which motor ids. It also specifies that some joints are "dual" joints where the arm is moved using two servos driving in opposite directions (for example: ``elbow_flex_controller``).

This configuration file is read into the rosparam server by ``launch/smart_arm.launch`` and passed to the ``dynamixel_controllers/controller_spawner.py`` node.

The controller node reads the configuration and talks to the dynamixel actuators over the serial bus. It publishes joint states under ``<controller_name>/state`` and listens for commands on the ``<controller_name>/command`` topic.

For example, to command the shoulder pan joint to move to the -1 radians position:

```console
$ rostopic pub -1 /shoulder_pan_controller/command std_msgs/Float64 -- -1
```

Similarly, you can echo the current joint state:

```console
$ rostopic echo /shoulder_pan_controller/state
```

