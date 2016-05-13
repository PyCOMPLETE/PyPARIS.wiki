PyPARIS provides **three different executables** to run simulations with different parallelization modes:     

1. To run in **parallel with multiprocessing** (without MPI):

    ../multiprocexec.py -n 3 sim_class=Simulation.Simulation

2. To run **serial**:

    ../serialexec.py sim_class=Simulation.Simulation

3. To run in **parallel with MPI**:

    mpiexec -n 4 ../withmpi.py sim_class=Simulation.Simulation