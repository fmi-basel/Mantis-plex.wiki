Welcome to the scMultipleX Wiki!
# Overview
![Asset 11scMultiplex](https://user-images.githubusercontent.com/25291742/227532508-f752d20f-d448-49e0-a544-6cf3c4ad1614.png)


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

Note to Windows users: use power shell, or Putty.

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

run_scmultiplex --help

run_scmultiplex --cpus 10 --config /tungstenfs/scratch/gliberal/Users/MY_SAVE_DIR/demo.ini --tasks 0 1 2 3 4 5 6 7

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

and can be run on any Linux machine with this conda environment.

run_scmultiplex --cpus [NUM CORES, INT] --config [PATH TO .INI CONFIG] --tasks [TASKS TO RUN]

Use `run_scmultiplex --help` for details on arguments. 

Note:

- --cpus default is number of cores available for the process on the machine
- --tasks available are integers 0 - 7

### On CPU cluster
To run on CPU cluster, configure the clusterme.sh file. An example file is located at:

/tungstenfs/scratch/gliberal/Code/Common/Repositories/clusterme.sh

From vcl1043, navigate to folder containing clusterme.sh and run:

`sbatch clusterme.sh`







