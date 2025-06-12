Ensure that [requirements](https://github.com/DjentleViBe/PIRO/wiki/Requirements) for building are fulfilled for Operating System and hardware.

## Devices program
Run the command ```./makeall.sh```. The executable file is created in the ```./bin``` folder.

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