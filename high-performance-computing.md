Here a brief introduction is provided for how to run job  on high performance computing clusters (supercomputers), with [JURECA](https://www.fz-juelich.de/ias/jsc/EN/Expertise/Supercomputers/JURECA/JURECA_node.html) used as an example.

# Information on JURECA

JURECA utilises [SLURM](https://slurm.schedmd.com/) as workload manager. A manual on how to use SLURM with JURECA can be found [here](http://www.fz-juelich.de/SharedDocs/Downloads/IAS/JSC/EN/JURECA/jureca_batch_system_manual.html?nn=1803776).

JURECA has 24 cores per node, thus jobs should use multiple of 12, or 24, cores. As long as 24, or less, jobs are given to a node, only physical cores are used, otherwise hyperthreading will be invoked.

Information on how to connect to JURECA via ssh can be obtained [here](http://www.fz-juelich.de/SharedDocs/FAQs/IAS/JSC/EN/Supercomputers/FAQ_generation_ssh_key.html?nn=1803800)

*Quick reminder*: Files can be copied directly from Linux command line, for instance, by utilising `scp` as follows ([see](https://stackoverflow.com/questions/343711/transferring-files-over-ssh)):

```bash
# copy from local machine to remote machine
# single file
scp localfile user@host:/path/to/where/you/want/the/file

# directory
scp -r directory user@host:/path/to/where/you/want/the/directory
```

or 

```bash
# copy from remote machine to local machine
# single file
scp user@host:/path/to/remote/file localfile

# directory
scp -r user@host:/path/to/remote/directory localdirectory
```

# Running PROPTI on JURECA

Clone the PROPTI repository

```bash
git clone https://github.com/FireDynamics/propti.git
```

The JURECA system supports [environment modules](https://modules.readthedocs.io/en/latest/), which allow to choose various versions of software, like compilers, MPI and other libraries.

Once you are logged in, you can list the available modules (just for information) with

```bash
module avail
```

The following section outlines the needed procedure to load modules. For convenience, there is a script containing all needed modules here [jureca.modules](https://github.com/FireDynamics/propti/blob/master/resources/jureca/jureca.modules). 

**Note**: These modules can also be loaded from within a batch script, an example script is provided [jureca.modules](../blob/master/resources/jureca/jureca.modules) as well.

<!-- 
First, you need to load a python version, here 3.6.3, as follows:

```bash
module load Python/3.6.3
```
 -->

First, you should load a package containing python (here 3.6.1) with numpy, scipy, etc.:

```bash
module use /usr/local/software/jureca/OtherStages
module load Stages/2017b 

module load Intel/2018.1.163-GCC-5.4.0 IntelMPI/2018.1.163
module load SciPy-Stack/2017b-Python-3.6.3
module load mpi4py/2.0.0-Python-3.6.3
```

And finally, a serial version of FDS is needed:

```bash
module use --append ~larnold/modules_fire
module load FDS/6.5.3-gnu720-serial
```

To check the module setup, run

```bash
module list
```

which should show you the following output

```bash
> module list 

Currently Loaded Modules:
  1) GCCcore/.5.4.0              (H)   8) imkl/2018.1.163       15) expat/.2.2.4       (H)  22) GMP/6.1.2            29) PostgreSQL/9.6.5
  2) binutils/.2.29              (H)   9) bzip2/.1.0.6     (H)  16) libpng/.1.6.32     (H)  23) XZ/.5.2.3       (H)  30) protobuf/.3.4.1                (H)
  3) StdEnv                      (H)  10) zlib/.1.2.11     (H)  17) freetype/.2.8.1    (H)  24) libxml2/.2.9.6  (H)  31) gflags/.2.2.1                  (H)
  4) icc/.2018.1.163-GCC-5.4.0   (H)  11) ncurses/.6.0     (H)  18) gperf/.3.1         (H)  25) libxslt/.1.1.31 (H)  32) Python/3.6.3
  5) ifort/.2018.1.163-GCC-5.4.0 (H)  12) libreadline/.7.0 (H)  19) fontconfig/.2.12.4 (H)  26) libffi/.3.2.1   (H)  33) SciPy-Stack/2017b-Python-3.6.3
  6) Intel/2018.1.163-GCC-5.4.0       13) Tcl/.8.6.7       (H)  20) X11/20170314            27) libyaml/.0.1.7  (H)  34) mpi4py/2.0.0-Python-3.6.3
  7) IntelMPI/2018.1.163              14) SQLite/.3.20.1   (H)  21) Tk/.8.6.7          (H)  28) Java/1.8.0_144       35) FDS/6.5.3-gnu720-serial
```

The above steps are collected in `jureca.modules`, i.e. to load the environment, just call

```bash
source path/to/propti/resources/jureca.modules
```

Now you need to install (only once) spotpy. It should be installed locally, i.e. in your home directory. It will be placed in ~/.local/lib and will be recognized by the selected python interpreter.

```bash
pip install --user spotpy
```