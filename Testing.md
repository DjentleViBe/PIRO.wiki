The test suite is designed to build the binaries and run the mock cases provided in the ```Test```folder. 

## Test steps:
1. Ensure both build and run [requirements](https://github.com/DjentleViBe/PIRO/wiki/Requirements) are fulfilled for hardware and Operating System. 
2. Clone the repo ```git clone https://github.com/DjentleViBe/PIRO.git```

3. Ensure proper permissions by setting ```chmod +x ./maketest.sh```. From the repository root directory, run the command:
```bash
./maketest.sh -d <DEVICEID> -p <PLATFORMID>
``` 

```DEVICEID``` and ```PLATFORMID``` are the numbers noted in Step 1.

The logs for different Test cases are output to ```./logs/test_<casename>```.

## Test codes:

| Print dialog              | Description |
| --- | --- |
|**Build : SUCCESSFUL**   | program compilation completed |
|**Run : KERNEL SUCCESSFUL** | kernel binaries compiled |
|**Test : RUNS SUCCESSFUL**     | All the tests ran without issues |


