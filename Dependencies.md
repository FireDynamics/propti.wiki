Note: this overview is preliminary and will be adapted in the future. 

While using PROPTI, there are some dependencies to be aware of: 
- Propti is written in Python 3.6.
- Python packages necessary:
   - numpy
   - pandas
   - scipy
   - matplotlib
   - typing
   - spotpy >=1.3.14
- [SPOTPY](https://github.com/thouska/spotpy) is used as algorithm library and some other functionality, like MPI execution of algorithms and creating data bases.
- For parallel computing, mpi4py is used.
- FDS needs to be compiled without MPI (serial).

It may be helpful to install the [Anaconda](https://www.anaconda.com/download/) distribution of Python 3.6. By using "pip", SPOTPY can be easily installed.

