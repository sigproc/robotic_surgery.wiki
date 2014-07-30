# Overview

> **NOTE** I created a package called ``dynamixel_playground`` in [a branch](https://github.com/rjw57/robotic_surgery/tree/dynamixel-playground) if you want to follow along.

ROS has a [driver and controller package](http://wiki.ros.org/dynamixel_controllers) for the Dynamixel actuators. Each actuator has a unique id and actuators are daisy-chained together. The *input* port is on the left and the *output* port is on the right. The images below show a single actuator wired into the USB-to-dynamixel adaptor.

**FIXME: Image**

The default ros container we use has the dynamixel drivers installed. Note that, in the Makefile, we have to explicitly expose ``/dev/ttyUSB0`` to the container. This device is the USB serial device which the USB-to-dynamixel adaptor appears as. If, for some reason, on your machine this is different, we'll need to change the Makefile.

# Setting actuator id

Each actuator is factory-programmed with an id of "1". The ``dynamixel_driver`` package has a utility to change the id:

```console
ros@e69ce9ff2a9c:~$ rosrun dynamixel_driver change_id.py                     
Usage: change_id.py [options] OLD_ID NEW_ID                                  
                                                                             
Changes the unique ID of a Dynamixel servo motor.                            
                                                                             
Options:                                                                     
  -h, --help            show this help message and exit                      
  -p PORT, --port=PORT  motors of specified controllers are connected to PORT
                        [default: /dev/ttyUSB0]                              
  -b BAUD, --baud=BAUD  connection to serial port will be established at BAUD
                        bps [default: 1000000]                               
```

For example, to change the actuator with id "1" to have id "2":

```console
ros@e69ce9ff2a9c:~$ rosrun dynamixel_driver change_id.py 1 2  
Changing motor id from 1 to 2...  done                        
Verifying new id...  done                                     
```

# Sending commands to the actuator

Following [the tutorial](http://wiki.ros.org/dynamixel_controllers/Tutorials/CreatingJointPositionController), I created the ``dynamixel_playground`` package in [a personal branch](https://github.com/rjw57/robotic_surgery/tree/dynamixel-playground).
