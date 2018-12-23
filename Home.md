The Python Parallel Ring Simulator (PyPARIS) is a python tool which allows to perform intensive computing tasks using a **set of CPUs logically arranged in a ring structure**. It can be used in combination with the [PyECLOUD](https://github.com/PyCOMPLETE/PyECLOUD) and [PyHEADTAIL](https://github.com/PyCOMPLETE/PyHEADTAIL) codes for the simulation of **e-cloud effects on accelerator beam dynamics**.

A description of the tool and of its usage is available for [single-bunch](http://indico.cern.ch/event/547910/)
 and [multi-bunch](https://indico.cern.ch/event/776089/) modes.
The simulation to be performed is completely arbitrary and can be defined by writing a **Simulation Class** according to the template provided in the section:
 *  [[How to define your simulation (single bunch)]] 
 *  [[How to define your simulation (multibunch)]] 

Two **different implementations** are available, which use different libraries for the parallelisation (MPI and python multiprocessing). They can be exchanged at the moment of running the simulation, without needing any change on the Simulation Class, as described in the section:
 *  [[How to start your simulation]]