

# Installation Procedure
To install, you can simply clone this repository to local.

`git clone https://github.com/garikoitz/launchcontainers.git`

***

# prerequisition
To be able to use the features of this repository, you will need to have the following installed.

**Python 3.x+**

**docker/singularity**

**docker containers**: heudiconv/anatROIs/RTP-preproc/RTP-pipeline

To install docker containers

```
# To install heudiconv container:

# To install heudiconv container in docker:
docker pull nipy/heudiconv:0.11.6  # version 0.11.6 (not v0.11.6)


# To install heudiconv container in singularity:
singularity build heudiconv_0.11.6.sif docker://nipy/heudiconv:0.11.6
```
