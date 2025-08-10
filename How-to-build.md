Ensure that [requirements](https://github.com/DjentleViBe/PIRO/wiki/Requirements#building) for building are fulfilled for [OS and hardware](https://github.com/DjentleViBe/PIRO/wiki/Platforms#building). 

_For Windows, `.sh` files should be run via Git Bash._

## Devices program
Run the command ```./makedevice.sh```. The executable file is created in the ```scripts/<OS>``` folder.

## Simulation program
Run the command ```./makeall.sh```. The executable file is created in the ```./bin``` folder.

## Kernel program
To compile just the kernels:
1. Run the command ```./makeall.sh```.
2. Then run:
```bash
./runall.sh -f setup.ini 1
```
The binaries are saved to the ```./bin/assets/kernels``` folder.