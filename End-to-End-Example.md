The following examples are given to demonstrate the use case of the software. The respective ```.ini```files are located in the ```Èxamples```folder

| Casename              | filename |
| --- | --- |
|[Advection Equation](#advection-equation)   | AdvEqn.ini |
|[Heat Equation](#heat-equation) | HeatEq.ini
|[LU Decomposition](#lu-decomposition)     | LUDecomp.ini |


## Quick installation:

1. Ensure that all [requirements](https://github.com/DjentleViBe/PIRO/wiki/Requirements) are fulfilled.
2. Run the command ```git config --global core.autocrlf false```
3. Clone the repo ```git clone https://github.com/DjentleViBe/PIRO.git```
4. Download the ```.zip``` from the latest [release](https://github.com/DjentleViBe/PIRO/releases/) for your Operating System. Extract the contents to the repository folder.
5. From the repository root directory, run the command:
```bash
./bin/<program name>
``` 

| program name              | Operating Sytem |
| --- | --- |
|```Piro_devices_MACOS```   | MacOS (x64) |
|```Piro_devices_WIN.exe``` | Windows(x64)|
|```Piro_devices_LIN```     | Linux (x64) |

Platform(```platform_id```) and device(```id```) numbers are printed to console. Take a note of the numbers for the hardware where you intend to run the simulation.

6. The ```Examples``` folder in the repository directory provides ```.ini``` files for various cases. Replace the lines ```platform_id``` and ```id``` in these files based on output from Step 5.
7. From the root directory of the repository, run:
```bash
cp ./Examples/<filename>.ini ./dependencies/assets/setup.ini
```
Replace ```<filename>``` with the name of the ```.ini``` file you want to use.

8. From the root directory of the repository, run: 
```bash
./runall.sh -f setup.ini 0
```
```.vth``` are output inside ```./bin/<casename>``` folder. 
