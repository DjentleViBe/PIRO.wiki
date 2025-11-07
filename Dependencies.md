The provided [script](https://github.com/DjentleViBe/PIRO/wiki/Requirements)  script automates the installation of these packages by detecting OS and hardware.  Users who prefer to manage dependencies manually or through other means (such as **vcpkg**, **Conan**, **Spack**, or container images) can do so as long as the listed tools and libraries are available at build / run time.

The lists below shows the dependencies used by the project for different Operating Systems
# Linux
This project requires the following tools and libraries. Users may install them using any method they prefer (system package manager, manual build, container, etc.). The table lists **minimum required versions** and **OS-specific hints**.

| Dependency             | Min Version | Ubuntu / Debian                  | Arch Linux         | SUSE / openSUSE      |
|------------------------|------------|---------------------------------|------------------|--------------------------|
| wget                   | 1.20       | wget                            | wget             | wget                     | 
| git                    | 2.35       | git                             | git              | git                      |
| rsync                  | 3.2        | rsync                           | rsync            | rsync                    |
| clinfo                 | 1.0        | clinfo                          | clinfo           | clinfo                   |
| make                   | 4.3        | make                            | make             | make                     |
| g++ / C++ compiler     | 12         | g++ / build-essential           | g++              | g++ / gcc-c++            |
| libc / standard C lib  | 2.34       | libc6, libc6-dev, linux-libc-dev | libc            | glibc                    | 
| OpenCL ICD loader      | 3.0        | ocl-icd-opencl-dev              | ocl-icd          | ocl-icd-devel            | 
| POCL / OpenCL runtime  | 3.0        | pocl                            | pocl             | pocl, pocl-devel         |
| PCI utilities          | –          | pciutils                        | pciutils         | pciutils                 |

# Windows
Install [git](https://git-scm.com/install/windows)

The build and run process is carried out using [cygwin](https://www.cygwin.com). The following packages should be installed through Cygwin:
- wget
- tar
- bash
- make
- gcc-core
- gcc-g++
- vim
- rsync

Make sure Cygwin’s `/usr/bin` is added to the environmental variables.


