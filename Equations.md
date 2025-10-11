Custom equations can be defined within [solve.cpp](https://github.com/DjentleViBe/PIRO/blob/main/src/solve.cpp). 

To define a scalar equation used for solving Partial Differential Equations (PDE), the template is as follows:
```
case 0: { 
         Piro::scalarMatrix UEqn(solver.ddt_r("T") = solver.laplacian("T", "Alpha"));
         UEqn.Solve(time);
         break;
}
```
It represents the discretised form of a transient diffusion equation for a scalar field — in this case, T. This code defines a solver case using a ```switch``` statement. Each case block builds and solves a specific scalar equation using the Piro solver framework.
| Component              | Meaning |
|-------------------------------|---------------|
|```case 0:```|Defines the ```simindex``` parameter in [setup.ini](https://github.com/DjentleViBe/PIRO/blob/main/dependencies/assets/setup.ini)|
|```{ ... }```|The curly braces create a scoped block where variables defined inside (like UEqn) only exist within that case.|
| ```Piro::scalarMatrix```  | Declares a scalar matrix object to hold the coefficients and source terms of a discretized scalar equation.|
| ```UEqn```           | The name of the equation object.           |
| ```solver.ddt_r("T")```         |Represents the time derivative term          |
|```solver.laplacian("T", "Alpha")```|Represents the diffusion term using the diffusivity ```Alpha```.|
|=|Assembles the equation by equating the time derivative to the diffusion term|
|```break;```|Exits the case block to prevent fall-through to the next case.|

To add a new case, ```case 0``` can be incremented and the equation can be defined inside ```{ ... }```. ```simindex``` and other scalar variables must then be updated accordingly in [setup.ini](https://github.com/DjentleViBe/PIRO/blob/main/dependencies/assets/setup.ini)
After making these changes, the program must be [rebuilt](https://github.com/DjentleViBe/PIRO/wiki/how-to-build) for the updates to take effect.
