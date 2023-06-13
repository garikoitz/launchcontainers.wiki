# Installation Procedure

To install, you can simply clone this repository locally.

```sh

git clone https://github.com/garikoitz/launchcontainers.git

```

***

# Prerequisites

## Required

To be able to run launchcontainer, the following software are required:

1) **Python 3.10.9+**

2) **Singularity 3.5.2+** 

&ensp;&ensp;
To download Singularity follow this link: https://docs.sylabs.io/guides/3.0/user-guide/installation.html 

3) **heudiconv 0.13.1+**

&ensp;&ensp;
Currently, the `launchcontainers` is built for launching DWI analysis pipelines. In future versions, we will add more functionality to the `launchcontainers` so that it can launch the pRF pipeline, fMRIprep and etc. For now, we need to install heudiconv to convert the dicom to nifti, so that it fulfills the requirement of DWI analysis pipelines.

&ensp;&ensp;
To install heudiconv:

``` sh
# To install heudiconv container in docker:
docker pull nipy/heudiconv:0.11.6  # version 0.11.6 (not v0.11.6)


# To install the heudiconv container in singularity:
singularity build heudiconv_0.11.6.sif docker://nipy/heudiconv:0.11.6

```
&ensp;&ensp;
Or download heudiconv following this link:https://hub.docker.com/r/nipy/heudiconv


4) **DWI analysis containers**: 

&ensp;&ensp;
[anatROIs](https://hub.docker.com/r/garikoitz/anatrois)

&ensp;&ensp;
[RTP-preproc](https://hub.docker.com/r/garikoitz/rtppreproc)

&ensp;&ensp;
[RTP-pipeline](https://hub.docker.com/r/garikoitz/rtp-pipeline)

5) **Python packages in the `/launchcontainers/launchcontainers/requirement.txt`**

## Recommended

Considering that you may work on Linux, the following soft is highly recommended to help you keep track of your folder structure and to easily install the Python packages.

1) **tree 2.1.0**

2) **miniconda 3**

3) **git**



