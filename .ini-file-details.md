The software solves a system of equations on a discretised 3D domain with Boundary Conditions using numerical methods. In its current stage, the mesh used is of structured cartesian type. Input values for the simulation can be configured using the following files:

- [setup.ini](#setup.ini)

- [solver.ini](#solver.ini)

- [distribution.ini](#distribution.ini)

*This list shall be updated when more features are added.*

## setup.ini
This configuration file defines key parameters used to run the simulation. The command for running the simulation : ```./runall.sh -f <setup.ini>```
If the setup file is renamed, filename in the command needs to be updated accordingly. The following sections explain the various parameters that are contained within this file.

### [File]
Folder and file management section.

* #### casename
Used for naming the simulation folder inside ```./bin``` where the results are exported.

* #### restart
If restart = 1, the contents of the folder with name ```casename``` is deleted.

* #### simindex
Integer value to indicate various prebuilt equations to solve.
| sim index              | Equation name | Equation |
| --- | --- | --- |
|0|Heat equation|$\frac{dT}{dt}$ + $\alpha$ . $\nabla^2$|
|1|Advection equation|$\frac{dU}{dt}$ + $\vec{v}$ . $\nabla$|
|2|Continuity equation|$\frac{d\rho}{dt}$ + $\nabla$ . ($\rho$ $\vec{U}$)|

### [Device]
This section sets the device used for the simulation. The id and platformid can be fetched running the following executables:

*Table: Executable files for different Operating Systems*

| program name              | Operating Sytem |
| --- | --- |
|```Piro_devices_MACOS```   | MacOS (x64) |
|```Piro_devices_WIN.exe``` | Windows(x64)|
|```Piro_devices_LIN```     | Linux (x64) |

* #### id
Set the id parameter retreived after running the file from Table 1.

* #### platformid
Set the platformid retreived after running the file from Table 1.

* #### type
Mode 0 runs on CPU (serial), mode 1 on CPU (parallel), and mode 2 on GPU (parallel).

### [Mesh]
Settings used for the discretisation of the 3D domain

* #### Mesh Type
0 for Cartesian grid

* #### o
Sets the origin of the block in ```x, y, z``` coordinates.

* #### n
Sets the number of cartesian grids in ```x, y, z``` direction.

* #### l
Sets the size of the block in ```x, y, z``` direction.

* #### s
Sets the scale of the block in ```x, y, z``` direction.

### [Simulation]
Parameters used for running the simulation. Multiple values / variables / fields should be separated by whitespace.

* #### Constants
Constants to be used the equations go here. For example,
```Constants = Alpha Hbar2m```

* #### Values
Set the values for the constants from the previous section. For example,
```Values = 0.1```

* #### Scalars
Scalar fileds to be used in the equations go here. For example,
```Scalars = P```

* #### Vectors
Vector fields to be used in the equations go here. For example,
```Vectors = U```

### [IC]
The section initialises the constants and variables used in the equations.

* #### type
Mode 0 sets all the values from the values section, Mode 1 sets values from a ```*.ini``` file and Mode 2 sets values from a ```.csv``` file. Multiple entries should be seperted by whitespace and needs to be ordered as 

```Scalar_1, Scalar_2...Scalar_n, Vector_1, Vector_2...Vector_n```

* #### filename
For Modes 1 and 2, this takes filenames for the Scalars and Vectors. File details for mode 1: ```filename```.ini under ```dependencies/assets/IC```.

File details for mode 2: ```filename```.csv under ```dependencies/assets/IC```

### [BC]
This sections gives details on setting Boundary Conditions for the domain block.
Formatting follows as explained under [IC](#[ic]) section

* #### type
Mode ```0``` : Dirichlet, Mode ```1``` : Neumann, Mode ```2```: Robin, Mode ```3```: Mixed, Mode ```4```: Cauchy
Faces order : YZ, YZ + l, XZ + b, XZ, XY, XY + h.

* #### property
Use Variable names from [Simulation section].

* #### values
set a constant value, use a .csv file from or .ini file from ```dependencies/assets/BC```. If the property is a vector, the values should be serialised. 

### [Schemes]
*Table: Spacial schemes*

| **Mode**                |**Scheme**                     |
| --- | --- |
|```1```                  | 1st order upwind              |
|```2```                  | 1st order downwind            |
|```3```                  | 1st order central difference  |
|```4```                  | Lax-Wendroff                  |

*Table: Temporal schemes*

| **Mode**                |**Scheme**                     |
| --- | --- |
|```11```                 | Forward Euler                 |
|```12```                 | Backward Euler                |
|```13```                 | Crank-Nicholson               |
|```14```                 | Leapfrog                      |
|```15```                 | RK2                           |
|```16```                 | RK4                           |

*Table: Matrix Solver*

| **Mode**                |**Scheme**                     |
| --- | --- |
|```27```                 | Implicit LU decomposition     |
|```40```                 | Jacobi like iteration         |

### [Solve]
Parameters used for solving equations.

* #### Data
Data formats to be sued for storing matrices:
0 - Compressed Sparse Row (CSR).
1 - Dense matrix.
2 - Hash tables.

* #### Timestep
Delta time used for time stepping in Implicit schemes.

* #### Total Time
Total time for running simultions in Implicit schemes.

* #### Iterations
Total number of iterations for running simulations in Expliit schemes

* #### Save
Iteration / Timestep frequency to write results to disk.

### [PostProcess]
Settings for exported results.

* #### RunICS
Mode 0 exports to Paraview in ```.vth``` format. Timesteps are exported in ```.vti``` format.

### [Debug]
Settings for logger.

* #### Verbose
Mode ```0``` - Information 

Mode ```1``` - Debug

Mode ```2``` - Warning

Mode ```3``` - Errors

Mode ```4``` - Trace

## distribution.ini
The scalars and vectors used in the simulation can be initialised with the following predefined functions.

### [Gaussian]
The probability density function of a Gaussian distribution is given by:
$$
f(x) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left( -\frac{(x - \mu)^2}{2\sigma^2} \right)
$$
Since the block is in 3D, the ```x, y, z``` values for each parameter in from the equation should be seperated by white space.

### [Vector]
Sets the vector values of each grid.

### [Coulomb]
The coulomb potential is given by:
$$
V(r) = -\frac{Z \cdot e^2 \cdot 10^{15}}{4\pi \varepsilon_0 (r + 10^{-10})}
$$
Since the block is in 3D, the ```x, y, z``` values for ```center``` should be separated by whitespace.

## solver.ini
Solver parameters can be set in this file.
### [JLI]
Settings Jacobi like iteration solver
* tolerence
Exit criteria for the iterations
* URF
Under relaxation Factor for the next iteration update
* max_iter
Maximum number iterations to try.

