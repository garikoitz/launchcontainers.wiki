

# Installation Procedure
To install, you can simply clone this repository to local.

`git clone https://github.com/garikoitz/launchcontainers.git`

***

# Prerequisites

## Must installed

To be able to run launchcontainer, the following software are MUST installed:

1) **Python 3.10.9+**

2) **singularity 3.5.2+** 

&nbsp;&nbsp;&nbsp;&nbsp; To download singularity follow this link: https://docs.sylabs.io/guides/3.0/user-guide/installation.html 

3) **heudiconv**

&nbsp;&nbsp;&nbsp;&nbsp; (currently we need to use heudiconv to convert the dicom to nifti, in future release, we will try to let launchcontainer launch heudiconv)

&nbsp;&nbsp;&nbsp;&nbsp;To install heudiconv:

```
# To install heudiconv container in docker:
docker pull nipy/heudiconv:0.11.6  # version 0.11.6 (not v0.11.6)


# To install heudiconv container in singularity:
singularity build heudiconv_0.11.6.sif docker://nipy/heudiconv:0.11.6

```
&nbsp;&nbsp;&nbsp;&nbsp;Or download heudiconv following this link:https://hub.docker.com/r/nipy/heudiconv


4) **containers**: [anatROIs](https://hub.docker.com/r/garikoitz/anatrois)/[RTP-preproc](https://hub.docker.com/r/garikoitz/rtppreproc)/[RTP-pipeline](https://hub.docker.com/r/garikoitz/rtp-pipeline)

5) spm12 （currently for anatrois, rtppreproc, and rtp-pipeline we don't need this. It's for adding other containers in the future）

6) **Python packages in the `/launchcontainers/launchcontainers/must_install.txt`**

## Recommended
Considering that you may work on Linux, the following soft is highly recommended to help you keep track of your folder structure and to easily install the Python packages.

1) **tree 2.1.0**

2) **miniconda 3**

3) **git**



