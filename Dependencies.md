The provided [script](https://github.com/DjentleViBe/PIRO/wiki/Requirements)  script automates the installation of these packages by detecting OS and hardware.  Users who prefer to manage dependencies manually or through other means (such as **vcpkg**, **Conan**, **Spack**, or container images) can do so as long as the listed tools and libraries are available at [build](https://github.com/DjentleViBe/PIRO/wiki/how-to-build) / [run](https://github.com/DjentleViBe/PIRO/wiki/how-to-run) time.

For systems equipped with NVIDIA GPUs, the supplied kernels were compiled using NVIDIA-SMI v575.64.05 and CUDA Version 12.9. To maintain compatibility across driver updates, kernels should be [recompiled](https://github.com/DjentleViBe/PIRO/wiki/how-to-build#kernel-program) when a different NVIDIA driver version is used. 

The lists below shows the dependencies used by the project for different Operating Systems
# Linux
This project requires the following tools and libraries. Users may install them using any method they prefer (system package manager, manual build, container, etc.). The table lists **minimum required versions** and **OS-specific hints**.

| Dependency             | Min Version | Ubuntu / Debian                  | Arch Linux         | SUSE / openSUSE      |
|------------------------|------------|---------------------------------|------------------|--------------------------|
| wget                   | 1.25.0       | wget                            | wget             | wget                     | 
| git                    | 2.50.1       | git                             | git              | git                      |
| rsync                  | 3.4.1        | rsync                           | rsync            | rsync                    |
| clinfo                 | 3.0.23.01.25        | clinfo                          | clinfo           | clinfo                   |
| make                   | 4.4.1        | make                            | make             | make                     |
| g++ / C++ compiler     | 15.1.1         | g++ / build-essential           | g++              | g++ / gcc-c++            |
| libc / standard C lib  | 2.42       | libc6, libc6-dev, linux-libc-dev | libc            | glibc                    | 
| OpenCL ICD loader      | 2.3.3-1        | ocl-icd-opencl-dev              | ocl-icd          | ocl-icd-devel            | 
| POCL / OpenCL runtime  | 3.0        | pocl                            | pocl             | pocl, pocl-devel         |
| PCI utilities          | 3.14.0-1          | pciutils                        | pciutils         | pciutils                 |

# Windows
Install [git](https://git-scm.com/install/windows)

The build and run process is carried out using [cygwin](https://www.cygwin.com). The following packages should be installed through Cygwin (3.6.4):
- wget (1.25.0)
- tar
- bash
- make (4.4.1)
- gcc-core (13.4.0)
- gcc-g++ (13.4.0)
- vim (9.1)
- rsync (3.3.0)

Make sure Cygwin’s `/usr/bin` is added to the environmental variables.

# MacOS
MacOS provides OpenCL framework included with Xcode command line tools, ensuring compatibility and ease of deployment without external dependencies.
