## Examples list
The following examples are given to demonstrate the use case of the software. The respective ```.ini```files are located in the ```Examples```folder. 

| Casename              | filename |
| --- | --- |
|Advection Equation  | AdvEqn.ini |
|Heat Equation | HeatEq.ini
|LU Decomposition    | LUDecomp.ini |

Parameters can be adjusted according to the [configuration](https://github.com/DjentleViBe/PIRO/wiki/Configuration) guidelines. The software can be compiled from source or installed using precompiled binaries. For instructions on compiling the software from source, refer to the [building](https://github.com/DjentleViBe/PIRO/wiki/how-to-build) instructions. The section below outlines the steps to install the software and run a sample case.

## Quick installation:
*For Windows, all commands should be run using Git Bash*
1. Ensure that [requirements](https://github.com/DjentleViBe/PIRO/wiki/Requirements) for running are fulfilled. 
2. Clone the repo ```git clone https://github.com/DjentleViBe/PIRO.git```
3. Download the ```.zip``` from the latest [release](https://github.com/DjentleViBe/PIRO/releases/) for your Operating System. Extract the contents to the repository folder. (```bin```folder should lie in the repository folder). 

4. The ```Examples``` folder in the repository directory provides ```.ini``` files for various cases. Replace the lines ```platform_id``` and ```id``` in these files based on ```Platform``` and ```Device``` numbers noted respectively from Step 1.

Example output from step 1.
```
Platform 0 : NVIDIA CUDA
  Device 0 : NVIDIA GeForce GTX 1050, NVIDIA Corporation
Platform 1 : Intel(R) OpenCL HD Graphics
  Device 0 : Intel(R) HD Graphics 630, Intel(R) Corporation
```
To use Intel GPU for example, ```id```= 0, ```platformid```= 1. *Numbers can change depending on your hardware*

5. From the root directory of the repository, run:
```bash
cp ./Examples/<filename>.ini ./dependencies/assets/setup.ini
```
Replace ```<filename>``` with the name of the ```.ini``` file you want to use.

6. The kernel binaries included were compiled specifically for NVIDIA GPUs on Windows (v576.80) and Linux (v575.57.08-5) and AMD GPUs on MacOS. If you're using different hardware or driver version, it is best to regenerate them. To do so, run the following command from the project’s root directory:

```bash
./runall.sh -f setup.ini 1
``` 

7. From the root directory of the repository, run: 
```bash
./runall.sh -f setup.ini 0
```
```.vth``` are output inside ```./bin/<casename>``` folder. Logs are output to ```./logs/setup.ini.txt```
