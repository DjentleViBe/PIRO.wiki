A typical numerical simulation consists of 3 major steps:
1. [preprocessing](#preprocessing)
Preparing the simulation input, mesh, parameters, and boundary conditions via ```setup.ini, solver.ini, distribution.ini```
2. [solving](#solving)
Running the numerical solver to compute the results.
3. [postprocessing](#postprocessing)
Analysing and visualising the computed data.

All the steps are executed at once with the command ```./runall.sh -f <setup.ini>```

## preprocessing
This step involves setting up the simulation environment. It includes
* Discretising the domain via the parameters provided in the ```setup.ini``` file.
* Defining the boundary conditions in the ```setup.ini``` file.
* Setting the initial conditions in the ```setup.ini``` based on the definitions from ```distribution.ini``` file.
* Configuring solver parameters via ```solver.ini``` files.

## solving
This step involves executing the numerical solver with the configured inputs.

## postprocessing
After the solver runs, results are written in VTK format (.vtk), which can be visualized using tools such as:
[Paraview](https://www.paraview.org/)

