The test suite is designed to build the binaries and run the mock cases provided in the ```Test```folder. 

## Test steps:
1. Ensure both build and run [requirements](https://github.com/DjentleViBe/PIRO/wiki/Requirements) are fulfilled for hardware and Operating System. 
2. To avoid Git changing line endings when you clone or commit, run:
```bash
git config --global core.autocrlf false
```
3. Clone the repo ```git clone https://github.com/DjentleViBe/PIRO.git```
4. From the repository root directory, run the command:
```bash
./bin/<program name>
``` 
| program name              | Operating Sytem |
| --- | --- |
|```Piro_devices_MACOS```   | MacOS (x64) |
|```Piro_devices_WIN.exe``` | Windows(x64)|
|```Piro_devices_LIN```     | Linux (x64) |

Take a note of the device and platform number where the simulation is intended to be tested.

5. Ensure proper permissions by setting ```chmod +x ./maketest.sh```. From the repository root directory, run the command:
```bash
./maketest.sh -d <DEVICEID> -p <PLATFORMID>
``` 

```DEVICEID``` and ```PLATFORMID``` are the numbers noted in Step 3.

The logs for different Test cases are output to ```./logs/test_<casename>```.

## Test codes:

| Print dialog              | Description |
| --- | --- |
|**Build : SUCCESSFUL**   | program compilation completed |
|**Run : KERNEL SUCCESSFUL** | kernel binaries compiled |
|**Test : RUNS SUCCESSFUL**     | All the tests ran without issues |


