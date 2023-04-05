Welcome to the scMultipleX Wiki!
# Overview
![Asset 11scMultiplex](https://user-images.githubusercontent.com/25291742/227532508-f752d20f-d448-49e0-a544-6cf3c4ad1614.png)

scMultipleX is a software package for feature extraction of microscopy imaging data. It provides workflows for feature extraction of segmentated objects (e.g. organoids) and single cells, and for linking of objects and cells over multiplexing rounds. It supports 2D and 3D imaging data, and single-round or multiplexed experiments. scMultipleX uses [Prefect](https://docs.prefect.io/) (v1.4) for parallelized processing, and assumes input data pre-proprecessed with [Drogon](https://github.com/fmi-basel/job-system-workflows).

The workflow consists of the following tasks:
- **Task 0 Build Experiment:** Initialize output data storage structure with [FAIM-HCS](https://github.com/fmi-faim/faim-hcs) (v0.1.1)
- **Task 1 Feature Extraction:** Perform 2D object-level and 3D single-cell-level feature extraction and nuclear to membrane linking
- **Task 2 Organoid Multiplex:** Link objects across multiplexing rounds
- **Task 3 Nuclear Multiplex:** Link nuclei within objects across multiplexing rounds
- **Task 4 Aggregate Features:** Output measured features for each round and objects type (e.g. organoids, nuclei, membranes)
- **Task 5 Combine Nuclear and Membrane Features:** Output combined nuclear and membrane features based on nuclear to membrane linking
- **Task 6 Aggregate Organoid Multiplex:** Output measured object features across multiplexing rounds
- **Task 7 Aggregate Nuclear Multiplex:** Output measured nuclear features across multiplexing rounds

# Installation

Create new conda environment with python 3.8+:

`conda create -n scmpx python=3.8`

Activate the conda environment:

`conda activate scmpx`

Install scMultipleX:

`pip install git+https://github.com/fmi-basel/gliberal-scMultipleX.git`


# Demo Run of scMultipleX
1. SSH or Remote Desktop to vcl1060.fmi.ch . For ssh you can use

`ssh user@vcl1060.fmi.ch`

Note to Windows users: use power shell, or Putty. **Don't forget to start a tmux / GNU screen session before starting a long analysis**.

2. Create an output directory (ex. username/scMultiplex-demo-test)

`mkdir /tungstenfs/scratch/gliberal/Users/MY_SAVE_DIR`

3. Copy demo config file (demo.ini) to own user folder

`cp -t /tungstenfs/scratch/gliberal/Users/MY_SAVE_DIR /tungstenfs/scratch/gliberal/Code/Common/Repositories/gliberal-scMultipleX/resources/scMultipleX_testdata/demo.ini`

4. Check that demo.ini it is copied over:

`ls /tungstenfs/scratch/gliberal/Users/MY_SAVE_DIR`

You should see the demo.ini file listed in directory

5. Edit this config file:
- You can edit the file on Tungsten via your local Tungsten mapped drive (W: by default on Windows) or via Remote Desktop (recommended for VPN users) to an FMI workstation
- Navigate to demo.ini and open it in favorite text editor (e.g. Notepad++)
- Change `base_dir_save` to MY_SAVE_DIR path, save.

6. Back to `vcl1060`, create a symbolic link for scMultipleX in your home directory bin folder. **This link is persistent and needs to be created only the first time running scMultipleX on a given machine**:
- `cd $HOME`
- `mkdir -p bin`
- `ln -s -t bin /tungstenfs/scratch/gliberal/Code/Common/Repositories/gliberal-scMultipleX/run_scmultiplex`
- `ls -l bin`

7. Run scMultipleX on test dataset

`run_scmultiplex --help`

Let's run each task one by one:

`run_scmultiplex --cpus 10 --config /tungstenfs/scratch/gliberal/Users/MY_SAVE_DIR/demo.ini --tasks 0`

`run_scmultiplex --cpus 10 --config /tungstenfs/scratch/gliberal/Users/MY_SAVE_DIR/demo.ini --tasks 1`

etc...

Or we can run multiple tasks at once:

`run_scmultiplex --cpus 10 --config /tungstenfs/scratch/gliberal/Users/MY_SAVE_DIR/demo.ini --tasks 0 1 2 3 4 5 6 7`

8. Check output folder!


# Configuring scMultipleX

### [00BuildExperiment]
> _General parameters for initializing FAIM-HCS experiment structure_

well_pattern = _Regex pattern for recognizing well ID_

raw_ch_pattern = _Regex pattern for recognizing channel ID in raw image files_

mask_ending = _Suffix of organoid segmentation image_

base_dir_raw = _Path to raw data directory (folder contains rounds)_

base_dir_save = _Path to save directory_

spacing = _Z,Y,X pixel spacing of region-extracted data in um/pix, comma-separated_

overview_spacing = _Y,X pixel spacing of well overview images, comma-separated_

round_names = _Names of multiplexing rounds, comma-separated_

### [00BuildExperiment.round_R0]
> _Round-specific parameters for initializing FAIM-HCS experiment structure. 
> Include this subsection for each round and update name, e.g. round_R1_

name = _Round name_

nuc_ending = _Suffix of nuclear segmentation image_

mem_ending = _Suffix of membrane segmentation image_

root_dir = _Path to raw data directory for this round_

fname_barcode_index = _Number of underscores in Yokogawa barcode, integer_

organoid_seg_channel = _Image channel used for organoid segmentation, e.g. C01_

nuclear_seg_channel = _Image channel used for nuclear segmentation, e.g. C01_

membrane_seg_channel = _Image channel used for membrane segmentation, e.g. C04_

### [01FeatureExtraction]
> _Parameters used during feature extraction_

excluded_plates = _Folder name of plate (e.g. day2,day3) to exclude from analysis, comma-separated_

excluded_wells = _Well ID to exclude from analysis (e.g. A01,C06), comma-separated_

ovr_channel = _Image channel used for organoid segmentation, e.g. C01_

name_ovr = _Naming of regionprops file; always keep as `regionprops_ovr_`_

iop_cutoff = _Float value 0 to 1 for cutoff threshold for calling a nucleus inside a membrane. Recommended value is 0.6_\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_iop = number of pixels in intersection of membrane and nuclear label / number of pixels in nuclear label_\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Closer to 1 means better match_

### [02OrganoidLinking]
> _Parameters used during organoid linking_

iou_cutoff = _Float value 0 to 1 for cutoff threshold for matching RX to R0 object. Recommended value is 0.2_\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_iou = number of pixels in intersection of R0 and RX object label / number of pixels in union of R0 and RX object label_\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Closer to 1 means better match_

# Running scMultipleX

### On Linux machines
scMultipleX is installed on tungsten at:
scratch/gliberal/Code/Common/Repositories/gliberal-scMultipleX

and can be run on any Linux machine with this conda environment. See Demo Run section for more details.

Use `run_scmultiplex --help` for details on arguments. 

To run:

`run_scmultiplex --cpus [NUM CORES, INT] --config [PATH TO .INI CONFIG] --tasks [TASKS TO RUN]`


Note:

- --cpus default is number of cores available for the process on the machine
- --tasks available are integers 0 - 7

### On CPU cluster
To run on CPU cluster a submission script needs to be created. A basic example that can be used as a start is located at:

`/tungstenfs/scratch/gliberal/Code/Common/Repositories/gliberal-scMultipleX/clusterme.sh`

1. Copy clusterme.sh to your own folder, for example MY_SAVE_DIR \
`cp -t /tungstenfs/scratch/gliberal/Users/MY_SAVE_DIR /tungstenfs/scratch/gliberal/Code/Common/Repositories/gliberal-scMultipleX/clusterme.sh`
2. Edit clusterme.sh and change the `config_path` and the `--job-name` options with your favorite edit
3. SSH to vcl1043 \
`ssh user@vcl1043.fmi.ch`
4. navigate to folder containing clusterme.sh using the `cd` command \
`cd /tungstenfs/scratch/gliberal/Users/MY_SAVE_DIR`
5. run `sbatch clusterme.sh`


# Feature Extraction Documentation

* x_pos_pix: x-centroid 
* y_pos_pix: y-centroid 
* z_pos_scaled: z-centroid scaled by the z-spacing anisotropy
* z_pos_img: z-centroid without scaling, matches spacing of raw and label image
* surface_area: surface area of object in pixels, calculated with marching cube algorithm
* volume_pix: volume of object, taking into account z-spacing anisotropy




