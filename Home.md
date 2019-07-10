# Introduction

PROPTI is a Python module, written in Python 3.6, 3.5. It provides a frame work for inverse modelling (or optimisation) of parameters in computer simulation. It's focused on handling the communication between simulation software and optimisation algorithms. 
Up to now, "a Statistical Parameter Optimization Framework for Python" [SPOTPY](http://fb09-pasig.umwelt.uni-giessen.de/spotpy/) is used to provide a library of algorithm implementations. The Fire Dynamics Simulator [FDS](https://www.nist.gov/services-resources/software/fds-and-smokeview) is used for the simulation side of things.

For newcomers to inverse modelling in fire (safety) simulation, PROPTI may serve as a good starting point. Specifically, its documentation and examples are aimed to provide a smooth entrance. Also, due to its generalised structure, input scripts can easily shared and discussed with collaborators. Furthermore, the open design of this framework allows it to be connected to arbitrary simulation software and/or algorithm libraries. Thus, PROPTI is not limited to fire safety engineering. Although, for now only SPOTPY and FDS connections are implemented, due to the current focus of the authors work.

# Features

Input files, that are used to steer the inverse modelling process, are written in Python syntax. The user needs to provide templates for the simulation software input files and files of the experimental (target) data. PROPTI will collect all necessary files and group them in a separate directory. Meta-data is collected, as well and stored in a easy-to-use way for documentation and post processing purpose. Means to interact with the PROPTI framework via the command line are provided, even though its methods can of course be used in individually written Python scripts, as already known from the Python ecosystem.

Since the input file templates are text files, connection to arbitrary simulation software, which uses text input files, is relatively simple. Furthermore, the parameter set is generated, using the simulation software with which the actual simulation project is to be conducted, later on. Thus, the parameter set takes the limitations and advantages of said simulation software into account right from the start. However, this makes the parameter sets model specific.

Parallel execution of the algorithms is provided by the respective SPOTPY algorithms. Further parallelisation is provided within the PROPTI framework. Thus, it is relatively easy to set up inverse modelling processes across multiple simulation setups, for instance material parameter estimation based on different experiments.

Basic functionality for data analysis of the inverse modelling process is provided out of the box.


# Citation

PROPTI is listed to ZENODO to get Data Object Identifiers (DOI) and allow for citations in scientific papers. You can find the necessary information here: 

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.1188756.svg)](https://doi.org/10.5281/zenodo.1188756)



# Overview

The PROPTI scripts are written in Python 3.6, 3.5. Emphasis has been put into compatibility with different operating systems (Mac OS, Linux and Windows) by utilisation of the os package. On the most basic level the scripts provide definition of data structures and elementary functions that are used throughout the package. 

The scripts are open source and participation, in order to maintain their code or add further functionality, is very welcome. For you to work on the scripts, keep in mind there are some code style conventions to be maintained for the PROPTI framework. In general the style guide for Python code [PEP 8](https://www.python.org/dev/peps/pep-0008/#maximum-line-length) is to be followed.

- [Dependencies](https://github.com/FireDynamics/propti/wiki/Dependencies)
    - Information on software needed to utilise PROPTI.
- [Getting Started](https://github.com/FireDynamics/propti/wiki/getting-started)
    - Introduction on how to use PROPTI, with examples.
- [Technical Documentation](https://github.com/FireDynamics/propti/wiki/Technical-Documentation)
    - Provides a detailed overview over the PROPTI scripts.
- [Parallel Computing](https://github.com/FireDynamics/propti/wiki/parallel-computing)
    - Introduction on how to utilise parallel computation with PROPTI.
- [High Performance Computing](https://github.com/FireDynamics/propti/wiki/high-performance-computing)
    - Describes how to use PROPTI on large-scale computing clusters (supercomputer). Focus is set on the usage of [JURECA](http://www.fz-juelich.de/ias/jsc/EN/Expertise/Supercomputers/JURECA/JURECA_node.html).
- [PROPTI Data Structure](https://github.com/FireDynamics/propti/wiki/propti-data-structure)
    - Overview on how different parts of PROPTI are connected together by exposing the hierarchical structure.


# Publications

The following publications are available:
- Conference paper ESFSS 2018, Nancy (France): [PROPTI – A Generalised Inverse Modelling Framework](https://www.researchgate.net/publication/327655651_PROPTI_-_A_Generalised_Inverse_Modelling_Framework)

- FSJ paper, September 2019: [Application cases of inverse modelling with the PROPTI framework](https://doi.org/10.1016/j.firesaf.2019.102835)

- Data set for the ESFSS 2018, Nancy (France): [PROPTI – A Generalised Inverse Modelling Framework - Data Set](https://zenodo.org/record/2538851)