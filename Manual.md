# General workflow of launchcontainers

0) Download the config files to your local path

1) Edit the config files to fit your analysis plan

2) Run launchcontainers.py in prepare file mode

3) Check if all the files are ready to go

4) Run launchcontainers.py in launch mode

# Practical instructions of launchcontainers
By now, we assume that you have already git cloned this repository at `github/launchcontainers`, converted DICOM to nifti, and installed all the required software. 

Now you have opened your command line apps and started your project:

1. Create the project folder with your Dicom raw data, and converted nifti data. 

&nbsp;&nbsp;&nbsp;&nbsp; At your base directory: 
> `$ mkdir /TESTDATA/PROJ01`

&nbsp;&nbsp;&nbsp;&nbsp; navigate to PROJ01 folder by:
> `$ cd /TESTDATA/PROJ01`

&nbsp;&nbsp;&nbsp;&nbsp; create dicom and nifti folder by:
> `$ mkdir nifti dicom`

&nbsp;&nbsp;&nbsp;&nbsp; copy your dicom and nifti data to corresponding folders:
> `$ scp path/to/your/dicom ./dicom/`
> `$ scp path/to/your/nifti ./nifti/`

&nbsp;&nbsp;&nbsp;&nbsp; navigate to nifti folder. The working directory will be `TESTDATA/PROJ01/nifti`


**2.** Prepare required config files for launchcontainer. We will take the example of the anatROIS container in this practical tutorial. 

&nbsp;&nbsp;&nbsp;&nbsp; Copy generic configs from `github/laucncontainer/example_configs`

> `$ scp ~/github/launchcontainers/example_configs/example_lc_config.yaml lc_config.yaml`

> `$ scp ~/github/launchcontainers/example_configs/example_subSesList.txt subSesList.txt`

&nbsp;&nbsp;&nbsp;&nbsp; Copy container specific configs from `github/laucncontainer/example_configs/container_especific_configs`
> `$ scp ~/github/launchcontainers/example_configs/container_especific_configs/anatrois/4.2.7_7.1.1/example_config.json config.json`

3. Edit the three config files based on your analysis demands. More documentation on how to edit configs are in progress.

4. (optional) Check the documentation and help for launchcontainer, it will give you some explanation on the flags: 

> `$ python ~/github/launchcontainers/launchcontainers/launchcontainers.py -h`

**5.** Use the **prepare mode** of launchcontainer to create symlinks and auto-check if all the required files are in place.

> `$ python ~/github/launchcontainers/launchcontainers/launchcontainers.py -lcc lc_config.yaml -ssl subSesList.txt -cc config.json` 

&nbsp;&nbsp;&nbsp;&nbsp; (Hint: use `tab` to autofill the name of file and directory to reduce human error)

**6.** Navigate to analysis folder`~/TESTDATA/PROJ01/nifti/derivatives/anatrois_4.2.7_7.1.1/analysis-####` to check if all three config files are copied and are the same as you wish.

**7.** After checking the configs and preparing the input file, you can use the **launch mode** to finally launch your jobs to cluster:

> `$ python ~/github/launchcontainers/launchcontainers/launchcontainers.py -lcc lc_config.yaml -ssl subSesList.txt -cc config.json --run_lc` 
