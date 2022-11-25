

# Installation Procedure
To install, you can simply clone this repository to local.

`git clone https://github.com/garikoitz/launchcontainers.git`

***

# Prerequisites
To be able to use the features of this repository, you will need to have the following installed.

1) **Python 3.x+**

&nbsp;&nbsp;&nbsp;&nbsp;_Option A: BIDScoin_

2) **BIDScoin**

&nbsp;&nbsp;&nbsp;&nbsp;To install BIDScoin follow this link: https://bidscoin.readthedocs.io/en/latest/installation.html

&nbsp;&nbsp;&nbsp;&nbsp;_Option B: docker **or** singularity, and docker containers_

&nbsp;&nbsp;&nbsp;&nbsp;2a. **docker** or 2b. **singularity**

&nbsp;&nbsp;&nbsp;&nbsp;To download docker follow this link: https://docs.docker.com/get-docker/ 

&nbsp;&nbsp;&nbsp;&nbsp;_Alternatively_

&nbsp;&nbsp;&nbsp;&nbsp;To download singularity follow this link: https://docs.sylabs.io/guides/3.0/user-guide/installation.html 


3) **docker containers**: [heudiconv](https://hub.docker.com/r/nipy/heudiconv)/[anatROIs](https://hub.docker.com/r/garikoitz/anatrois)/[RTP-preproc](https://hub.docker.com/r/garikoitz/rtppreproc)/[RTP-pipeline](https://hub.docker.com/r/garikoitz/rtp-pipeline)

&nbsp;&nbsp;&nbsp;&nbsp;To install docker containers

```
# For example, to install heudiconv container:

# To install heudiconv container in docker:
docker pull nipy/heudiconv:0.11.6  # version 0.11.6 (not v0.11.6)


# To install heudiconv container in singularity:
singularity build heudiconv_0.11.6.sif docker://nipy/heudiconv:0.11.6
```
