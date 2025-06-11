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
From the project root directory, execute the command:
```bash
./runall.sh -f <setup.ini> 0
``` 

*If the setup file is renamed, the filename argument(```setup.ini```) in the run command needs to be updated accordingly. The log file output and the results folder name will then match the renamed setup file.*