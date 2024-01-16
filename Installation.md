# Prerequisites

To use `Launchcontainers`, there are required modules and environment settings. We recommend first, installing the required modules. Secondly, creating a virtual environment for `Launchcontainers` and installing the required environment settings. We also provide a list of recommended system modules and Python packages that may help you have a better experience on CentOS.

---
### Required

- **Singularity**

&ensp;&ensp;&ensp;&ensp;
type: system module

&ensp;&ensp;&ensp;&ensp;
version: 3.5.2+

&ensp;&ensp;&ensp;&ensp;
To download Singularity follow this link: https://docs.sylabs.io/guides/3.0/user-guide/installation.html 

- **DWI analysis containers**: 

&ensp;&ensp;&ensp;&ensp;
type: singularity images

&ensp;&ensp;&ensp;&ensp;
[anatROIs](https://hub.docker.com/r/garikoitz/anatrois)

&ensp;&ensp;&ensp;&ensp;
[RTP-preproc](https://hub.docker.com/r/garikoitz/rtppreproc)

&ensp;&ensp;&ensp;&ensp;
[RTP-pipeline](https://hub.docker.com/r/garikoitz/rtp-pipeline)

- **Miniconda 3**

&ensp;&ensp;&ensp;&ensp;
type: system module

&ensp;&ensp;&ensp;&ensp;
`miniconda3` is a useful tool to manage Python dependencies and virtual environment

- **Python**

&ensp;&ensp;&ensp;&ensp;
type: environment setting

&ensp;&ensp;&ensp;&ensp;
version: 3.9-3.11
**Stable version**: 3.10.9 all the development are done under 3.10.9

### Recommended

- **Tree 2.1.0**

&ensp;&ensp;&ensp;&ensp;
type: system module

&ensp;&ensp;&ensp;&ensp;
`tree` can help you visualize folder structure and check if the symbolic links have been successfully created

- **Git**

&ensp;&ensp;&ensp;&ensp;
type: system module

- **[Poetry](https://python-poetry.org/docs/basic-usage/)**

&ensp;&ensp;&ensp;&ensp;
type: system module

- **Heudiconv**

&ensp;&ensp;&ensp;&ensp;
type: system module

&ensp;&ensp;&ensp;&ensp;
To install heudiconv:

``` sh
# To install heudiconv container in docker:
docker pull nipy/heudiconv:0.11.6  # version 0.11.6 (not v0.11.6)


# To install the heudiconv container in singularity:
singularity build heudiconv_0.11.6.sif docker://nipy/heudiconv:0.11.6

```
&ensp;&ensp;&ensp;&ensp;
Or download heudiconv following this link:https://hub.docker.com/r/nipy/heudiconv


# Installation
## For beginner and intermediate users
### 1) create a virtual environment for `Launchcontainers`
```sh
conda create -n yourenvname python=3.10.9
```

### 2) installing `Launchcontainers` using 
```sh

pip install launchcontainers==0.0.6

```

## For developers
Please refer to [Poetry](https://python-poetry.org/docs/basic-usage/) for more information. 'Launchcontainers' follows `Poetry` packaging example and also uses `Poetry` to publish to PyPi. In the repo, there are defined `pyproject.toml`, and 'poetry.lock' that you can play with.

### 1) create a virtual environment for `Launchcontainers`
```sh
conda create -n yourenvname python=3.10.9
```
### 2) git clone this repository locally.

```sh

git clone https://github.com/garikoitz/launchcontainers.git

```
### 3) use `Poetry` to download the dependencies you need 
```sh

poetry shell

```

