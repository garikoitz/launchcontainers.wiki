# How to use launchcontainers

## 1. Convert dicom to nifti in BIDS by calling (BIDScoin or heudiconv)

**Option A: BIDScoin**


Prerequisites: BIDScoin installation

To install BIDScoin, follow the instructions below:

https://bidscoin.readthedocs.io/en/stable/installation.html


Once BIDScoin is installed, we start with the following steps:

_**1.1**_ First we need to launch python 3

For example, in the command prompt type:

```
Python3
```

_**1.2**_ Second, we are going to create to variables containing the path for input folder and the output folder.
The input folder contains the separate folder for each subject. In each subject folder, there should be separate folders containing the diffusion images and the anatomical T1w images.

For example:

```
INPUT = "/path/to/folder/containing/dicom/"
OUTPUT = "/path/to/folder/output/Nifti/"
```

_**1.3**_ Third, we are going to select the folders containing the diffusion and the T1w images and create a study bidsmaps, using BIDSmapper as explained in the documentation below:
https://bidscoin.readthedocs.io/en/stable/workflow.html

To start the BIDS mapper:

```
bidsmapper $INPUT $OUTPUT
```

_**1.4**_ Then, in the GUI editor, under the tab "BIDS map" we will see the data samples from the input folder we defined in step 1.2.
The column "DICOM input" contains the names of each dicom image.
The column "BIDS output" contains the names of the created output files.
The column Action contains the button "Edit". 
By pressing the button "Edit", we chose the right option from the drop-down menu of "Modality"(under "BIDS output") for each of the files., and we press "OK".
- If the file is a diffusion image, we chose the option "dwi"
- If the file is a T1w image, we chose the option "anat"
- If the file is neither a diffusion or a T1w image, we chose the option "leave_out"

_**1.5**_ After we finish with every file in the list, we click on "Save" to save the BIDS map in the output folder.

_**1.6**_ Finally, we convert all dicom files to Nifti using the BIDS mapper 

```
bidscoiner $INPUT $OUTPUT
```


**Option B: heudiconv**

For instructions on how to use heudidonv, visit:
https://heudiconv.readthedocs.io/_/downloads/en/latest/pdf/

or see Prerequisite 3b. in [Installation](Installation)




## 2. create symbolic links of data for running containers.
To facilitate the processing and save space, you can choose to create symbolic links for raw data, preprocessed data for the next steps.
To create symbolic links, first you have to edit the config_launchcontainer.json. You can find an example in this depository and edit from there
variables are explained below:

> **basedir**: the project root directory

> **rpe**:

> **tool**: specify which container to run, choose between anatROIs, rtppreproc and rtp-pipeline, with corresponding version, this should be consistent with your container name.

> **analysis**: user-defined batch code

> **annotfile**: if you want to use surface annote files for anatROIs, this would be the place you define where the zip file is.

> **mniroizip**: if you want to use MNI space ROIs for rtp-pipeline, define it, so anatROIs can convert it to native space.

> **pre_fs**:True if you finished anatROIs.

> **pretoofs**: anatrois_xx, the container with version used in the finished anatROIs step.

> **preanaylsisfs**: analysis code used in existing anatROIs results.

> **prefs_zipname**: the zip file prefix that contains recon-all results from freesurfer

> **pretoolpp**: the preproc results that are going to feed to rtp-pipeline

> **preanalysispp**: preproc analysis code

> **codedir**: the location where the launchcontainers are

> **host**: host machine to run the computations. You should create an field as BCBL/DIPC in the example.

> **logdir**: location to store the log files

> **tmpdir**: location to write temporary files. Important: you must have write permission on this location, otherwise program might fail.

> **container**: the directory of singularity container files.


BCBL/DIPC are two examples to configure your environment. In those fields you can define the amount of memory/cores to request, which queue to submit the tasks, and the singularity version. Those fields highly depend on your high performance computer system. qsub_generic.py reads those variables and passes them to qsub_generic.sh and runSingularity.sh. If you want user-defined fields to take effect, you have to adapt those three files correspondingly.


To run it,
```
python3 createSymLinks.py example_config_launchcontainer.json
```


## 3. launch containers: anatROIs, RTP-preproc, and RTP-pipeline.
before launch corresponding containers, the config.json has to be edited to adapt your environment and aims (see section #2). Once you have done the configuration, you can simply launch the containers by running:
```
python3 qsub_generic.py example_config_launchcontainer.json
```


