Welcome to the launchcontainers wiki!
![logo launchcontainers](https://user-images.githubusercontent.com/48440236/262432285-053520da-d40c-4128-bf7c-d6f6d3bac21f.png)
# Launchcontainers

`Launchcontainers` is a Python-based program built to automatically launch containerlized analysis. `Launchcontainers` takes `config.ymal`, `container.json`, and `subject-session-list.txt` as inputs. Using **1 line** of bash command, it will automatically send jobs to HPC clusters regarding your computing demands. 

`Launchcontainers` is well-suited for multi-subject, multi-session datasets. It will save a lot of time if you need analysis your entire dataset with different parameters multiple times.  

In future versions, we will add more functionalities so that you can launch all the MRI data analysis pipelines such as `Heudiconv`, `fMRIprep`, `pRF pipelines` and etc. Please keep track of this repo and if you have any questions or suggestions, don't hesitate to contact Gari: garikoitz@gmail.com and Tiger: t.lei@bcbl.eu 

# Workflow of `Launchcontainers`
![workflow_lc](https://github.com/garikoitz/launchcontainers/assets/48440236/0c7596a6-463a-4a57-81e7-208bdd28a099)

`Launchcontainers` has **two modes** :
 * **Prepare mode**: 
    - Prepare folder structures that obey BIDS specifications.
    - Prepare input files under `/BIDS/derivatives/$container_name/analysis-$analysis_name`(through symbolic links to save spaces).
    - Backup the command link inputs under `/BIDS/derivatives/$container_name/analysis-$analysis_name` and under `/BIDS/derivatives/$container_name/analysis-$analysis_name/sub-$sub/ses-$ses/output/log`.
    - Generate job scripts for `Run` mode. 
 * **Run mode**: 
    - Launch the job scripts to cluster through [dask](https://docs.dask.org/en/stable/deploying-hpc.html). 
    - Backup computing logs and errors under `/BIDS/derivatives/$container_name/analysis-$analysis_name/sub-$sub/ses-$ses/output/log`. 




# More documentation

* [Home](Home)
* [Installation](Installation)
* [Manual](Manual)
    - [Edit configs](Manual)
    - [Launch `prepare` mode](Manual)
    - [Launch `run` mode](Manual)
* [Reporting, Contribution, and citation](Reporting,-Contributing,-and-Citation)
* [Supplement: How to use HeuDiConv](How-to-Use-HeuDiConv)
