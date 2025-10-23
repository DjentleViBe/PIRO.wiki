Ensure that [requirements](https://github.com/DjentleViBe/PIRO/wiki/Requirements) for running are fulfilled for [OS and hardware](https://github.com/DjentleViBe/PIRO/wiki/Platforms). 

Once the ```Piro_requirements_run``` scripts are executed, the platform number (```platformid```) and device number (```id```) printed to the console are to be entered in the ```setup.ini``` where the simulation is intended to be run.

For Windows, all commands should be run using Git Bash.
## Simulation program
1. Use one of the examples provided or setup your own configuration by editing the ```./dependencies/assets/setup.ini``` file directly.
2. If using an example file, from the root directory of the repository, run:
```bash
cp ./Examples/<filename>.ini ./dependencies/assets/setup.ini
```
Replace ```<filename>``` with the name of the ```.ini``` file you want to use.

3. The kernel binaries included in the latest [release](https://github.com/DjentleViBe/PIRO/releases/) were compiled specifically for NVIDIA GPUs on Windows(v576.80) and Linux(v575.57.08-5) and AMD GPUs on MacOS. If you're using different hardware or driver version, it is best to regenerate them. To do so, run the following command from the project’s root directory:
```bash
./runall.sh -f <setup.ini> 1
``` 
_The above command builds the OpenCL kernels._

4. From the project root directory, execute the command:
```bash
./runall.sh -f <setup.ini> 0
``` 
_The above command runs the simulation according to the parameters specified in_```setup.ini```.

*If the setup file is renamed, the filename argument(```setup.ini```) in the run command needs to be updated accordingly. The log file output and the results folder name will then match the renamed setup file.*