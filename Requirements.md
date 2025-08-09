# Requirements
The provided binaries are currently built and supported only for the x86_64 architecture.
### Hardware
* **Architecture:** x86_64 (64-bit Intel or AMD CPU)
* CPU or GPU with OpenCL (>= 1.2). See [OpenCL hardware compatibility](https://opencl.gpuinfo.org/). 
* Memory: At least 4 GB RAM recommended (depends on problem size).

## Running
The scripts below install the required dependencies for running the software.

### Operating System
* **Linux** : Download [Piro_requirements_run](https://djentlevibe.github.io/PIRO/scripts/linux/Piro_requirements_run.tar.gz)

```
tar -xzf file.tar.gz
cd Piro_requirements_run
chmod +x Piro_requirements_run.sh
sudo ./Piro_requirements_run.sh
```
* **Windows 10+** : Download [Piro_requirements_run](https://djentlevibe.github.io/PIRO/scripts/windows/Piro_requirements_run.zip)
  
    Ensure system is running the latest driver version for CPU / GPU. [Nvidia](https://www.nvidia.com/en-us/drivers/) [AMD](https://www.amd.com/en/support/download/drivers.html) [Intel](https://www.intel.com/content/www/us/en/developer/articles/tool/opencl-drivers.html)
  - Extract the folder.
  - Run Piro_requirements_run.bat by Right Click > Run as Administrator.
* **macOS 10.14+** (with OpenCL support) : [Piro_requirements_run](https://djentlevibe.github.io/PIRO/scripts/macos/Piro_requirements_run.pkg)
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

*Table showing packages installed based on Operating System*

|Operating System | Packages|
|-----|-----|
|Linux|```opencl-nvidia git clinfo ocl-icd```|
|Windows|```Cygwin make wget tar bash gcc-core gcc-g++ vim```|
|MacOS|```xcode-select brew git```|

### Visualisation Tool:
* [ParaView](https://www.paraview.org/) or any VTK-compatible viewer

***

## Building
### Operating System
   - **Linux** : Arch Linux 2025.05.01, kernel 6.14.4
   - **Windows** : Windows 10+
   - **macOS** : Sequoia 15.5 x64
### Framework and libraries
   - **Linux** : [opencl-nvidia 570.144-3](https://wiki.archlinux.org/title/GPGPU)
   - **Windows** : gitbash, [cygwin](https://www.cygwin.com)
   - **macOS** : Corefoundation, Accelerate, OpenCL
### Compiler
   - **Linux** : [g++ (GCC) 15.1.1 20250425](https://wiki.archlinux.org/title/GNU_Compiler_Collection)
   - **Windows** : [g++ (GCC) 11.4.0](https://cygwin.com/packages/summary/gcc-g++.html)
   - **macOS** : Apple clang version 17.0.0 ```xcode-select --install```
### Build Tools
   - **Linux** : [GNU Make 4.4.1](https://archlinux.org/packages/core/x86_64/make/)
   - **Windows** : [GNU Make 4.4.1](https://cygwin.com/packages/summary/make.html)
   - **macOS** : GNUmake 3.81

