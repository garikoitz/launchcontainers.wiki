# Installation Procedure

There are four ways to run (and hence install) RTP:

## Docker container
* Install a docker client in your machine
* Launch the command: `docker pull garikoitz/anatrois`
* We tested in Linux and macos [Notes about Docker in Windows: (Mengxing please edit this)]

## Singularity
Follow [this instructions](https://github.com/singularityhub/docker2singularity) for converting Dockers to singularity.
Our containers have been tested in Singularity, usually no further adjustments are required, but it can depend on Singularity installation specifics.

What we usually do to create singularity images is:
* Login to the HPC Cluster
* Module add `<latest singularity version>` (check writing `module avail` in the command line)
* `$ mkdir path/to/where/you/want/to/store/your_singularity_images`
* `$ cd path/to/where/you/want/to/store/your_singularity_images`
* `$ singularity ./nameOfContainer_versionOfContainer.sif docker://garikoitz/nameOfContainer:versionOfContainer`

## As part of the Flywheel platform
* Requires a paid Flywheel account, usually provided by your institution.
* If not available in the drop-down analysis gear list, ask your administration to install it.

## Directly in your machine
Everything inside the containers can be run natively. This means that you will need to have all the software that we install in the container installed in your machine. Once you do that, you can:
* Git clone the repositories, prepare the input data and config files and use the `bin/run` file
* WE DON'T RECOMMEND THIS PATH. There are other dependencies that we control on the Docker containers that can't be controlled. The libraries will be different, different version in all softwares...
* This should only be used for development and testing purposes. If you want to contribute to the tool by fixing bugs or adding functionalities please let us know and we will help setting it up. 
