# Requirements
### Hardware
* CPU or GPU with OpenCL (>= 1.2) support.
* Memory: At least 4 GB RAM recommended (depends on problem size).

## Running
### Operating System
* Linux
* Windows 10+
* macOS 10.14+ (with OpenCL support)
### git
* On Linux(Arch): ```sudo pacman -S git```
* On Windows: [Git for Windows](https://git-scm.com/download/win). All commands should be executed using Git Bash.
* On macOS: Install via Homebrew: ```brew install git```
### OpenCL drivers
- **Linux(Arch) :** Install the following packages based on hardware:

    - *Intel CPUs/GPUs:* ```intel-opencl-intel-runtime```

    - *AMD GPUs:* ```opencl-mesa```

    - *NVIDIA GPUs:* ```nvidia-utils``` and ```opencl-nvidia```

* **Windows :**
All commands should be executed using Git Bash.
   - Download and install the latest OpenCL runtime:
     - Intel provides a separate OpenCL runtime and drivers for their CPUs and integrated GPUs. Install OpenCL runtimes based on hardware :     [Intel CPUs/Integrated GPUs](https://www.intel.com/content/www/us/en/developer/articles/tool/opencl-drivers.html)
     - NVIDIA and AMD drivers include OpenCL support as part of their driver packages. No additional installation is required.
* **macOS**
OpenCL support is built into macOS by Apple; no separate installation is usually required. For the latest versions, verify via system updates or use third-party [tools](https://formulae.brew.sh/formula/clinfo) if needed.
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

