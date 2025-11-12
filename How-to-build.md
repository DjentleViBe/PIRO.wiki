Ensure that [requirements](https://github.com/DjentleViBe/PIRO/wiki/Requirements#build-requirements) for building are fulfilled for [OS and hardware](https://github.com/DjentleViBe/PIRO/wiki/Platforms#build-platform). For information on manually installing required packages, refer to the [dependencies](https://github.com/DjentleViBe/PIRO/wiki/Dependencies) section.

_For Windows, `.sh` files should be run via Git Bash._

## Devices program
The Devices program is used to detect and list available computing devices (e.g., CPUs, GPUs, or accelerators) that can be used by the simulation. To build it:

Run the command ```./makedevice.sh```. 

The executable file will be generated in the ```scripts/<OS>/``` folder.


_The [makedevice.sh](https://github.com/DjentleViBe/PIRO/blob/main/makedevice.sh) script internally invokes the build system tool_ ```make``` _to compile the program._

## Simulation program
The Simulation program runs the main application. To build it:

Run the command ```./makeall.sh```. 

The executable file will be generated in the ```./bin``` folder.

_The [makeall.sh](https://github.com/DjentleViBe/PIRO/blob/main/makeall.sh) script internally invokes the build system tool_ ```make``` _to compile the simulation program._

## Kernel program
To compile just the OpenCL kernels:
1. Run the command ```./makeall.sh```.
2. Then run:
```bash
./runall.sh -f setup.ini 1
```
The binaries are saved to the ```./bin/assets/kernels``` folder. 

_The [runall.sh](https://github.com/DjentleViBe/PIRO/blob/main/runall.sh) script compiles the kernel program (id = 1) or runs the simulation program (id = 0)._