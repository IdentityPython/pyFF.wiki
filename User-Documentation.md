The easiest way to run pyFF is to start with the docker image over at github.com/SUNET/docker-pyff but if you want to deploy your own version just do the regular python ./setup.py install dance and watch for all the dependencies. A virtualenv is highly recommended. Even if you decide not to use docker, a glance at the Dockerfile will help you figure out how and what to install. Note that a recent version of pykcs11 is required to talk to HSM.

There are two ways to use pyFF

* batch mode using the pyff cmdline
* daemon mode using the pyffd cmdline

In both cases pyFF needs a _pipeline_ - a set of instructions for what to do. A pipeline is a yaml file with a series of steps to perform. Steps include instructions for loading metadata, transforming, signing and publishing metadata using various mechanisms. Both batch and daemon mode share the same basic instruction set but batch mode is by nature limited to the instructions that make sense in batch mode. For instance, instructions (aka pipes) that deal with content-negotiation for HTTP and mdq only make sense when using pyff in daemon mode.

When used in batchmode pyff 