# Requirements

## MATLAB
R2014a or later

Toolboxes: Image processing, Signal processing, Parallel computing, Statistics and machine learning

Note that MATLAB 2017a or greater is required to use NVIDIA GTX 1080 series GPUs which require CUDA v8.0.

## Computer hardware
### NVIDIA GPU
Compute Capability 3.5 or greater is required (Kepler, Maxwell, Pascal or newer series). 

GPU memory of 4 GB or greater is recommended.

Note that GTX 1080 series requires CUDA 8.0 which is supported by MATLAB 2017a or greater.

### RAM
~1/4 of the maximum raw recording file size

## Software
### [Git](https://git-scm.com/downloads): Allows JRCLUST to update code from GitHub by running "jrc git-pull"

### [Microsoft Visual C++ 2013 (v12)](https://www.dropbox.com/s/jrpmto1mwdp4uga/en_visual_studio_express_2013_for_windows_desktop_with_update_5_x86_web_installer_6815514.exe?dl=1)

This is optional if you want to run other spike sorting software (such as Kilosort) through JRCLUST interface

### NVIDIA CUDA toolkit for GPU: Please install the correct version for your Matlab version

* MATLAB R2017a: [CUDA v8.0](https://developer.nvidia.com/cuda-downloads)

* MATLAB R2016a,b: [CUDA v7.5](https://developer.nvidia.com/cuda-75-downloads-archive)

* MATLAB R2015b: [CUDA v7.0](https://developer.nvidia.com/cuda-toolkit-70)

* MATLAB R2015a: [CUDA v6.5](https://developer.nvidia.com/cuda-toolkit-65)

* MATLAB R2014b: [CUDA v6.0](https://developer.nvidia.com/cuda-toolkit-60)

### [Latest NVIDIA GPU driver](http://www.nvidia.com/Download/index.aspx)

# Installation