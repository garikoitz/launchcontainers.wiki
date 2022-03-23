

# Installation Procedure
To install, you can simply clone this repository to local.

`git clone https://github.com/garikoitz/launchcontainers.git`

***

# prerequisition
To be able to use the features of this repository, you will need to have the following installed.

**Python 3.x+**

**docker/singularity**

**docker containers**: huediconv/anaROIs/RTP-preproc/RTP-pipeline

To install docker containers

```
# for example, anatrois container

# in docker:
docker pull garikoitz/anatrois       # latest version
docker pull garikoitz/anatrois:4.2.7-7.1.1   # specific version

# in singularity:
singularity build anatrois_4.2.7-7.1.1.sif docker://garikoitz/anatrois:4.2.7-7.1.1
```
