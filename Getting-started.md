1. To avoid Git changing line endings when you clone or commit, run:
```bash
git config --global core.autocrlf false
```

2. Clone the repo:
```bash
git clone https://github.com/DjentleViBe/PIRO.git
```

3. Download the ```.zip``` file for your Operating System from the latest [release](https://github.com/DjentleViBe/PIRO/releases/new).

4. Extract and copy the ```bin``` folder to the project root directory.

5. From the project root directory, execute the command:
```bash
./bin/<program name>
```
| program name              | Operating Sytem |
| --- | --- |
|```Piro_devices_MACOS```   | MacOS (x64) |
|```Piro_devices_WIN.exe``` | Windows(x64)|
|```Piro_devices_LIN```     | Linux (x64) |

Device details are printed to the console. The Platform and Device numbers for the corresponding hardware are to be entered in the ```setup.ini``` file to ensure the simulation runs on the intended device.