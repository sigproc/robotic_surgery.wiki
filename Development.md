This project makes use of [Docker](https://www.docker.com) in order to make sure that development machines do not become "special snowflakes" which cannot be reproduced. Docker allows lightweight "containers" to be created which wrap up an application and all of its dependencies. We make use of Docker in our build system to create a virtual machine image containing our software on each compile.

The "Dockerfile" and "Makefile" in this repo, therefore, contains all of the information required to re-create the development machine at any time.

# Useful pages

* [Getting started](Getting started) - a description of how to get up and running with development.

# The "zen" of development

We want to make sure that this project is useful for future students and somewhat robust against individual machines dying. To this end we are forced to be honest by doing all development within a (temporary) container. You can view this as forcing you to re-install your machine after each change. This makes sure that we 