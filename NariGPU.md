# Login via SSH:

```
ssh <your_usual_eth_handle>@narigpu01.ee.ethz.ch
```

# Storage Locations:
There is a local /scratch disk on narigpu01 with several 100GB available. It is much faster than your home directory, and the files stored in /scratch do not count towards your quota. Although, you need to be aware that it is not backupped. Please store your files in a subfolder /scratch/<your_username>/ to avoid a big mess in the /scratch disk.

# Install Conda
Use the script in https://computing.ee.ethz.ch/Programming/Languages/Conda Section 1   
When the script asks you, use the local option (i.e. localscratch)

# Create environment with CUDA12.1
To directly create an environment with CUDA 12.1 (with name physionet):
```
CONDA_OVERRIDE_CUDA=12.1 conda create --name physionet pytorch torchvision pytorch-cuda --channel pytorch --channel nvidia
```

# Install pytorch
make a conda environment and install pytorch. To use cuda the pytorch version has to be compatible with the current driver of the GPUs. 
The following commands have been tried and work:

```
# CUDA 10.6
conda install pytorch torchvision torchaudio pytorch-cuda=11.6 pytorch=1.13.1 -c pytorch -c nvidia
```

```
# CUDA 12.1
conda install pytorch==2.2.0 torchvision==0.17.0 torchaudio==2.2.0 pytorch-cuda=12.1 -c pytorch -c nvidia
```

you can use `nvidia-smi` to see the current CUDA and driver versions and try to install a newer version if needed. see also https://pytorch.org/get-started/previous-versions/  

Please also update this wiki page with the commands you used to install a newer pytorch version. 

# VS Code
Reminder, its possible to set up VSCode such that you can access the server comfortably like you would a local folder. 