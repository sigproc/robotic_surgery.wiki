# Developing the Robotic Surgery project

This project makes use of [Docker](https://www.docker.com) in order to make sure that development machines do not become "special snowflakes" which cannot be reproduced. Docker allows lightweight "containers" to be created which wrap up an application and all of its dependencies. We make use of Docker in our build system to create a virtual machine image containing our software on each compile.

The "Dockerfile" and "Makefile" in this repo, therefore, contains all of the information required to re-create the development machine at any time.

## Getting Started

### Install Ubuntu

We use Ubuntu 14.04 (code name "trusty") at CUED as a host OS. Download the [Ubuntu install image](http://www.ubuntu.com/download/desktop/thank-you?country=GB&version=14.04&architecture=amd64). Follow [the instructions](http://www.ubuntu.com/download/desktop/) on the Ubuntu website to create a bootable USB stick from the image:

* [Linux instructions](http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-ubuntu)
* [Windows instructions](http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-windows)
* [Mac instructions](http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-mac-osx)

### Install Docker

Before we can do anything else, we must [install Docker](https://docs.docker.com/installation/ubuntulinux/). We want to make use of the latest version of Docker and so we will install it from the upstream Docker repo:

```console
$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 36A1D7869245C8950F966E92D8576A8BA88D21E9
$ sudo add-apt-repository "deb https://get.docker.io/ubuntu docker main"
$ sudo apt-get update
$ sudo apt-get install lxc-docker
```

In order to avoid having to use ``sudo`` to run Docker each time, add yourself to the Docker group:

```console
$ sudo usermod -a -G docker `whoami`
```

> **NOTE:** You may have to log out and log back in for this to take effect.

Check that you can run docker commands without any errors. For example, try downloading the latest Ubuntu image for Docker:

```console
$ docker pull ubuntu
```

### Clone this repo

Make a project directory, change to it and run:

```console
$ git clone git@github.com:sigproc/robotic_surgery
$ cd robotic_surgery
```

Look at the [GitHub help](https://help.github.com/) if you're having trouble cloning the repo.

### Make an image

Try to build an image:

```console
$ make image
```

If that works, try logging into the image:

```console
$ make shell  # Log into a command line. Type 'exit' to quit.
$ make gui    # Launch a GUI session into the container.
```

### Compile the software

You can compile the software inside the currently running image:

```console
$ make        # Compile all the things
$ make test   # Test all the things
```

