Ensure that [requirements](https://github.com/DjentleViBe/PIRO/wiki/Requirements) for running are fulfilled for Operating System and hardware.

## Devices program
From the project root directory, execute the command
```bash
./bin/<program name>
```
| program name              | Operating Sytem |
| --- | --- |
|```Piro_devices_MACOS```   | MacOS (x64) |
|```Piro_devices_WIN.exe``` | Windows(x64)|
|```Piro_devices_LIN```     | Linux (x64) |

The device list is printed to the console. The corresponding platform number (```platformid```) and device number (```id```) are to be entered in the ```setup.ini``` where the simulation is intended to be run.

## Simulation program
1. Use one of the examples provided or setup your own configuration by editing the ```./dependencies/assets/setup.ini``` file directly.
2. If using an example file, from the root directory of the repository, run:
```bash
cp ./Examples/<filename>.ini ./dependencies/assets/setup.ini
```
Replace ```<filename>``` with the name of the ```.ini``` file you want to use.

3. From the project root directory, execute the command:
```bash
./runall.sh -f <setup.ini> 0
``` 

*If the setup file is renamed, the filename argument(```setup.ini```) in the run command needs to be updated accordingly. The log file output and the results folder name will then match the renamed setup file.*