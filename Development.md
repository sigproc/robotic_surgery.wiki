# Developing the Robotic Surgery project

This project makes use of [Docker](https://www.docker.com) in order to make sure that development machines do not become "special snowflakes" which cannot be reproduced. Docker allows lightweight "containers" to be created which wrap up an application and all of its dependencies. We make use of Docker in our build system to create a virtual machine image containing our software on each compile.

The "Dockerfile" and "Makefile" in this repo, therefore, contains all of the information required to re-create the development machine at any time.

## Getting Started

### Install Docker

Before we can do anything else, we must [install Docker](https://docs.docker.com/installation/ubuntulinux/). We use Ubuntu 14.04 (code name "trusty") at CUED as a host image. We want to make use of the latest version of Docker and so we will install it from the upstream Docker repo:

