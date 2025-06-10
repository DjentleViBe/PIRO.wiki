## Devices program
From the project root directory, execute the command
```bash
./bin/<program name>
```
The device list is printed to ```./logs/devices.txt```. This can be used to set the ``ìd`` and ```platformid``` inside ```setup.ini```

## Simulation program
From the project root directory, execute the command:
```bash
./runall.sh -f <setup.ini> 0
``` 

*If the setup file is renamed, the filename argument(```setup.ini```) in the run command needs to be updated accordingly. The log file output and the results folder name will then match the renamed setup file.*