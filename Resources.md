# Requirements

* Linear algebra - you won't get far without this
* Computer vision - specifically the pinhole camera model, barrel distortion, fundamental matrices, calibration and all that jazz.
* Linux, Python, IPython notebook and OpenCV. This is the quadrumpherate which you will need to master. The earlier you get playing, the better.

# Resources

## Wiki pages

* [Development guide](Development)

## Guides/tutorials

* ROS
 * [ROS turtlesim Tutorials](http://wiki.ros.org/turtlesim/Tutorials)
 * [An introduction to ROS and MoveIt!](www.youtube.com/watch?v=eMlGV94c5WU)
* Git
 * Git (unlike gist) is pronounced with a hard 'g'. In UK English it is a mild term of abuse. It was created by Linux Torvalds, the creator of Linux, who has a habit of naming software after himself.
 * https://try.github.io/ - experience git in the browser.
 * https://help.github.com/ - a wealth of task-focussed information
 * http://git-scm.org/book/ - a more in-depth book on git
* Python
 * Video workshops (long) - these are an ideal practical session to follow
  * [Hands on introduction to Python for the beginning programmer](http://pyvideo.org/video/2559/hands-on-intro-to-python-for-beginning-programmer).
  * [IPython in depth: high productivity interactive and parallel python](http://pyvideo.org/video/2577/ipython-in-depth-high-productivity-interactive-a-1) - IPython is an invaluable research tool
   
  > [Jasper's note] You can get the tutorial repository from https://github.com/ipython/ipython-in-depth. I had to manually install pyzmg and tornado to get ipython notebook to work.

 * [How to formulate a (science) problem and analyze it using Python code](http://pyvideo.org/video/2563/how-to-formulate-a-science-problem-and-analyze)

## Hardware

* [AX-18A Smart Robotic Arm Kit](http://www.crustcrawler.com/products/AX-18F%20Smart%20Robotic%20Arm/)
 * [Construction guide](http://crustcrawler.com/smart.pdf)
* [AX-18A Smart Actuator Technical Manual](http://support.robotis.com/en/product/dynamixel/ax_series/ax-18f.htm)

## Software

* [ROS - The Robot Operating System](http://www.ros.org)
* [MoveIt!](http://moveit.ros.org)
* [OpenCV](http://docs.opencv.org/)

### Driving USB2dynamixel

Some Googling around suggests that the stock Linux FTDI serial IO drivers should work with the USB2dynamixel however there are a couple of useful links:

* [The "official" Linux support](http://support.robotis.com/en/software/dynamixel_sdk/usb2dynamixel/usb2dxl_linux.htm) - This has all the hallmarks of a hardware vendor trying to do kernel programming and so it should *not* be used verbatim. However it may provide a useful reference for bug fixing. Also note the following:
  
  > Most kernels included in the Linux released in recent years contain the FT232RL driver for the FTDI used by the USB2Dynamixel.
Also, the default latency timer value is set as 1ms, so FTDI driver adjustments or installations for most will not be necessary.
* http://robosavvy.com/forum/viewtopic.php?t=3981 - Suggests changing the FTDI latency value from the default (16) to 2. This is backed up by the "official" information although that suggests re-compiling the kernel(!) rather than tweaking a sysfs knob. It is likely for our application that we won't need this but it is worth keeping around.

## ROS-specific

### Best practices/documentation

* [Unit testing guide](http://wiki.ros.org/UnitTesting) - All of our main ROS packages should have some unit testing.

## Camera & image stuff
* [Duong]: Disable the built in camera on a laptop:
 * use _lsusb_ to find out the address for the camera you want to disable. Also note down the id of the camera you want to disable
 * use _lsusb -t_ to get the port mapping
 * go to /sys/bus/usb/devices then use ls to check the format in which you display the address
 * to check if you have got the right address, use _cat /sys/bus/usb/devices/1-1.5/id{Vendor,Product}_ where 1-1.5 is what you suspect the address to the camera is. It will display the id of the device. Check if this id match with the id of the camera
 * run _echo "0" > /sys/bus/usb/devices/1-1.5/bConfigurationValue_ (replace 1-1.5 with the right port for the camera). You might have to do this from root by typing into the terminal _sudo su_ beforehand
* [Duong]: Check the name of the camera: go to /dev then use _ls_ to list out the files. File "video*" is the device name for cameras.
* [Jasper]: Remember to disable the integrated webcam first, use 'sudo chmod 666 /dev/video0' and then make delete all my work

### Useful packages

* [smart_arm_controller](http://wiki.ros.org/smart_arm_controller) - An existing controller for our arm.
* [URDF tutorial](http://wiki.ros.org/urdf/Tutorials) - URDF allows us to simulate our arm.