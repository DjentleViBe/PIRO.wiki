Ensure that [requirements](https://github.com/DjentleViBe/PIRO/wiki/Requirements#build-requirements) for building are fulfilled for [OS and hardware](https://github.com/DjentleViBe/PIRO/wiki/Platforms#build-platform). For information on manually installing required packages, refer to the [dependencies](https://github.com/DjentleViBe/PIRO/wiki/Dependencies) section.

_For Windows, `.sh` files should be run via Git Bash._

## Devices program
The Devices program is used to detect and list available computing devices (e.g., CPUs, GPUs, or accelerators) that can be used by the simulation. To build it:

Run the command ```./makedevice.sh```. 

The executable file will be generated in the ```scripts/<OS>/``` folder.

## Simulation program
The Simulation program runs the main application. To build it:

Run the command ```./makeall.sh```. 

The executable file will be generated in the ```./bin``` folder.

## Kernel program
To compile just the OpenCL kernels:
1. Run the command ```./makeall.sh```.
2. Then run:
```bash
./runall.sh -f setup.ini 1
```
The binaries are saved to the ```./bin/assets/kernels``` folder.