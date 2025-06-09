<p align="center">
<img src=https://github.com/DjentleViBe/PIRO/blob/main/pics/PIRO_logo_compressed.png width="200"/>
</p>
<p align="center" style="font-size: 18px;">G<b>P</b>U / C<b>P</b>U dr<b>I</b>ven nume<b>R</b>ical s<b>O</b>lver</p>

1. [What is PIRO?](#What-is-PIRO?)
2. [What is PIRO for?](#What-is-PIRO-for?)
3. [What problem does PIRO solve?](#What-problem-does-PIRO-solve?)
4. [What design principles underlie PIRO?](#What-design-principles-underlie-PIRO?)
5. [How does PIRO accomplish its goals?](#How-does-PIRO-accomplish-its-goals?)

# **What is PIRO?**

**PIRO** is an open-source C++/OpenCL software for performing high-performance numerical simulations. It provides modular solvers, supports various sparse formats and offers kernel-level customisation for advanced users. **PIRO** is designed for research and production workflows requiring scalable parallel matrix computations.

# **What is PIRO for?**
PIRO is designed to do the following -
* Cross-platform CPU / GPU matrix operations via OpenCL.
* Modular Partial Differential Equations solver.
* Export results in a standard format (e.g., .vtk).
* Benchmarking tools for simulation runs.

# **What problem does PIRO solve?**
Numerical solvers come in many forms depending on the hardware and parallelization techniques used. Many CPU-based solvers employ MPI (Message Passing Interface) to distribute computation across multiple processors or nodes, enabling scalable high-performance computing on clusters. On the other hand, GPU solvers often use [CUDA™](https://developer.nvidia.com/cuda-zone), which is a parallel computing platform and API specifically designed by NVIDIA® for accelerating applications on their GPUs. This software differentiates itself by using OpenCL, an open standard for parallel programming across heterogeneous platforms. By leveraging OpenCL, the solver can efficiently run on a wide variety of hardware, including CPUs, GPUs from different vendors, and other accelerators. This flexibility allows users to maximise performance without being tied to a single vendor or architecture.

# **What design principles underlie PIRO?**
* By using OpenCL, the software is designed to run efficiently across a wide range of hardware platforms — CPUs, GPUs, and other accelerators from multiple vendors. This avoids vendor lock-in and maximises user flexibility.
* The software separates mesh discretisation, datatype management (Dense, [CSR](https://en.wikipedia.org/wiki/Sparse_matrix?wprov=srpw1_0#Compressed_sparse_row_(CSR,_CRS_or_Yale_format)), [COO](https://en.wikipedia.org/wiki/Sparse_matrix#Coordinate_list_(COO)), [HT](https://en.wikipedia.org/wiki/Hash_table#:~:text=In%20computer%20science%2C%20a%20hash,that%20maps%20keys%20to%20values.)), and solver logic. This modularity allows for easy addition of new data types or differential operators by modifying only relevant components like solve.cpp.
* Exporting results in .vtk format ensures compatibility with widely used visualisation tools like ParaView, facilitating result analysis without proprietary viewers.

# **How does PIRO accomplish its goals?**
### Portability
The use of OpenCL allows the software to compile and run compute kernels—functions executed on the device (CPU, GPU, or other accelerators)—across different hardware platforms without requiring changes to the source code. These kernels are written in a platform-independent, C-like language defined by the OpenCL specification. During runtime, the software compiles these kernels into modular binaries (also known as program objects), which can be reused or cached. This design enables Dynamic compilation, Binary portability, Modular execution.
### Customisability
Example .ini files provide ready-to-run simulations, and the documentation explains the differential operator format. Users can modify solve.cpp to implement new equations, ensuring clear separation between the solver core and user-defined logic.
### Modularity and Extensibility
Outputting results in [.vtk](https://docs.vtk.org/en/latest/design_documents/VTKFileFormats.html) format allows users to leverage powerful, widely used visualisation tools like [ParaView®](https://www.paraview.org), facilitating analysis without proprietary software dependencies.