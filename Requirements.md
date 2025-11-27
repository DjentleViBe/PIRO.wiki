# Hardware
* CPU or GPU with OpenCL (>= 1.2). See [OpenCL hardware compatibility](https://opencl.gpuinfo.org/). 
* Memory: At least 4 GB RAM recommended (depends on problem size).

The binaries required for this project can be obtained in two ways:
- Build from source: Follow the [build](https://github.com/DjentleViBe/PIRO/wiki/Requirements/_edit#building) instructions.
- Download precompiled binaries: Follow the [run](https://github.com/DjentleViBe/PIRO/wiki/Requirements/_edit#running) instructions

# Runtime Requirements
The scripts below automates the installation of required dependencies to run the software. Please see [Platforms](https://github.com/DjentleViBe/PIRO/wiki/Platforms#binaries) for details on the provided binary files.
If your system uses a different architecture, please refer to the [Building](https://github.com/DjentleViBe/PIRO/wiki/Requirements/_edit#Building) instructions. For manual installation instructions refer to the [dependencies](https://github.com/DjentleViBe/PIRO/wiki/Dependencies/) section.

## **Linux** 
Download the .zip file from the GitHub repository by clicking the green Code button and selecting ```Download ZIP```. Extract the contents, then navigate to the project root folder and run:
```
chmod +x ./scripts/linux/Piro_requirements_run_rootless.sh
./scripts/linux/Piro_requirements_run_rootess.sh
chmod +x ./rundevice.sh
./rundevice.sh
```
```Piro_requirements_run_rootless.sh``` is used to install the necessary dependencies for the detected hardware and operating system without requiring root privileges.
If a privileged installation is desired, ```Piro_requirements_rootful.sh``` is provided for that purpose.
The ```rundevice.sh``` script is used to retrieve and display the list of available CPU and GPU devices in the console.

## **Windows** : Download [Piro_requirements_run](https://djentlevibe.github.io/PIRO/scripts/windows/Piro_requirements_run.zip)
  
Ensure system is running the latest driver version for CPU / GPU. [Nvidia](https://www.nvidia.com/en-us/drivers/) [AMD](https://www.amd.com/en/support/download/drivers.html) [Intel](https://www.intel.com/content/www/us/en/developer/articles/tool/opencl-drivers.html)
  - Extract the folder.
  - Run Piro_requirements_run.bat by Right Click > Run as Administrator.

## **MacOS** (with OpenCL support) : Download [Piro_requirements_run](https://djentlevibe.github.io/PIRO/scripts/macos/Piro_requirements_run.pkg)
  - Install ```Piro_requirements.pkg```
  - Run ```Piro_requirements_run.command``` from the ```Applications``` folder

Example output:
```
Platform 0 : Apple
  Device 0 : Intel(R) Core(TM) i7-9750H CPU @ 2.60GHz, Intel
  Device 1 : Intel(R) UHD Graphics 630, Intel Inc.
  Device 2 : AMD Radeon Pro 5300M Compute Engine, AMD
```
Note down the ```Platform``` and ```Device``` numbers where the simulation is intended to be run.

### Visualisation Tool:
* [ParaView](https://www.paraview.org/) or any VTK-compatible viewer

***

**Upon successful completion of the steps above, proceed to the [Run](https://github.com/DjentleViBe/PIRO/wiki/Requirements/_edit#running) section**

# Build requirements
Please see [platforms](https://github.com/DjentleViBe/PIRO/wiki/Platforms#building) for supported architecture and OS.
If you have Git installed, you can clone the repository by running:

```bash
git clone https://github.com/DjentleViBe/PIRO
```

If Git is not installed, you can download the source code as a ZIP file by visiting https://github.com/DjentleViBe/PIRO, clicking the Code button, selecting Download ZIP, and then extracting the archive to your desired location.
The scripts below install the required dependencies for building the software. To ensure build dependencies are fulfilled:
## Linux
From the project root directory run:
```
chmod +x ./scripts/linux/Piro_requirements_build.sh
./scripts/linux/Piro_requirements_build.sh
```
```Piro_requirements_build.sh```_installs the necessary dependencies for building the project._

## **Windows** : Download [Piro_requirements_build](https://djentlevibe.github.io/PIRO/scripts/windows/Piro_requirements_build.zip)
  
Ensure system is running the latest driver version for CPU / GPU. [Nvidia](https://www.nvidia.com/en-us/drivers/) [AMD](https://www.amd.com/en/support/download/drivers.html) [Intel](https://www.intel.com/content/www/us/en/developer/articles/tool/opencl-drivers.html)
  - Extract the folder.
  - Run Piro_requirements_build.bat by Right Click > Run as Administrator.


## **MacOS** (with OpenCL support) : Download [Piro_requirements_run](https://djentlevibe.github.io/PIRO/scripts/macos/Piro_requirements_run.pkg)
macOS does not require any additional build tools for compiling the software. Running the requirements script alone is sufficient.
  - Install ```Piro_requirements.pkg```
  - Run ```Piro_requirements_run.command``` from the ```Applications``` folder

Note : _ARM-based Macs are not supported by OpenCL_

**Upon successful completion of the steps above, proceed to the [Build](https://github.com/DjentleViBe/PIRO/wiki/Requirements/_edit#building) section**
