Before installing PyFETI we strongly recommend the use of [ANACONDA](https://www.anaconda.com/distribution/) and [git](https://git-scm.com/downloads).
PyFETI is supposed to work in both Windows and Linux system, but is not fully supported, so please let us know with you are facing any problem.

# Linux installation
```{r, engine='bash', count_lines}
mkdir PYFETI
cd PYFETI
git init 
git clone https://github.com/jenovencio/PYFETI.git
```

The command above should copy the remote files to your local system. Now, we must activate the Anaconda virtual environment and install PyFETI.

```{r, engine='bash', count_lines}
source activate $you virtual env$
python setup.py install
```

If you install PyFETI, you should run all unittest to make sure everything is properly working.
```{r, engine='bash', count_lines}
cd pyfeti/src/tests
python test_feti_solver.py
```

Almost every source file also contains unittests, so feel free to run all of them.
PyFETI uses mpi4pi and requires the installation of some mpi distribution, see [MSMPI](https://docs.microsoft.com/en-us/message-passing-interface/microsoft-mpi),
[IntelMPI](https://software.intel.com/en-us/mpi-library), and [OpenMPI](https://www.open-mpi.org/). Because multiple MPI implementation is supported, the user must create
an environment variable to set MPI path that must be used in PyFETI.

```{r, engine='bash', count_lines}
export MPIDIR=/program/mpi
```

Also, you can have multiple python virtual environments, then you must set an environment variable to specify which python.exe to use:


```{r, engine='bash', count_lines}
export 'PYTHON_ENV'=/condaenv/pyfeti
```

Now, it is time to run python and import pyfeti modules.

```{r, engine='bash', count_lines}
python
>>> import pyfeti
```

Have fun!