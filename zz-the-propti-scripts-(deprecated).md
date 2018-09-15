[[_TOC_]]

# The propti scripts
The propti scripts are written in Python 3.5. Emphasis has been put into compatibility with different operating systems (Mac OS, Linux and Windows) by utilisation of the os package. On the most basic level the scripts provide definition of data structures and elementary functions that are used throughout the package. 

The scripts are open source and participation, in order to maintain their code or add further functionality, is very welcome. For you to work on the scripts, keep in mind there are some code style conventions to be maintained for the propti framework. In general the style guide for Python code [PEP 8](https://www.python.org/dev/peps/pep-0008/#maximum-line-length) is to be followed.


## Propti 

The Propti scripts are the most basic scripts, used within the Propti framework. Those are:

+ data_structures.py
+ basic_functions.py
+ propti_monitor.py
+ spotpy_wrapper.py


### Data Structures

This script contains class definitions that allow the creation of objects used for data handling.

#### OptimiserProperties

OptimiserProperties is used to store basic parameters that are used by the optimiser. Its constructor knows five attributes:

+ algorithm: Values are of the string type, default is set to a shuffled complex evolutionary algorithm ('sceua').
+ repetitions: Values are of integer type, default is 1.
+ ngs: Valueas are of integer type, default is None. If no other value is provided during initialisation of the object, it will be set to the number of parameters to be optimised.
+ db_name: Values are of string type, default is 'propty_db'.
+ db_type: Values are of string type, default is 'csv'.

As algorithm the shuffled complex evolutionary algorithm from SPOTPY can be chosen. 

The number of repetitions are used as a stop criterion for the algorithm. If this number of repetitions is reached, the process will stop.

With ngs the number of complexes is described. If no value is provided, it will be set to the number of parameters, which are supposed to be optimised, by default.

SPOTPY can save the information created during the optimisation process in a data base file. Here, db_name provides the file name and db_type its extension.

OptimiserProperties has a method to transform its content into a string and print it to the screen, neatly ordered.

#### Parameter

Parameter is used to store general parameter values and meta data, for each given parameter. Its constructor knows eight attributes:

+ name: Values are of the string type, necessary input.
+ units: Values are of the string type, default is None.
+ place_holder: Values are of the string type, default is None.
+ value: Values are of the float type, default is None.
+ distribution: Values are of the string type, default is 'uniform'.
+ min_value: Values are of the float type, default is None.
+ max_value: Values are of the float type, default is None.
+ max_increment: Values are of the float type, default is None.

The Parameter name attribute is used for internal referencing.

The units are

To put the parameter values at the correct position into the template of the simulation input file the place_holder needs to be specified. During the preparation stage the place holder value is surrounded by the #-character. Thus, to mark the desired positions **in the template** the markers need to be of the following format: #marker# and respectively place_holder='marker'. The values for place_holder need to be string.

The parameter value may be set by the user, providing an initial guess for the algorithm. During the inverse modelling process the value will be updated by the new guess value.

Furthermore, the algorithm needs to be provided with some information on the range from which it is supposed to sample the parameter values. Here, min_value and max_value define the lower and upper bounds of this range. A distribution, by which the algorithm will take the samples, can be provided as well. A uniform distribution was chosen as default. Some algorithms may need max_increment to limit the step size, see SPOTPY documentation.

Parameter has a method to transform its content into a string and print it, ordered neatly.

#### ParameterSet

ParameterSet is used to collect different parameters defined before. Its constructor knows two attributes:

+ name: Values are of the string type, default is None.
+ params: Values are of the list type, default is None.

The name is used for internal referencing. Different Parameters are stored in the list params.

With the method __len__ the length (number of elements) of the list is provided as output.

Parameters can be put into the list using the append method and returned with __getitem__.

ParameterSet has a method to transform its content into a string and print it, ordered neatly.


#### DataSource

DataSource is used to store data and meta data of different data sources. Data sources are the data produced as a response by the simulation model (model data) and data used as target for the inverse modeling process (experimental data). Its constructor knows eight different attributes:

+ file_name: Values are of the string type, default is None.
+ header_line: Values are of the integer type, default is None.
+ label_x: Values are of the string type, default is None.
+ label_y: Values are of the string type, default is None.
+ x: Values are of the float type, default is None.
+ y: Values are of the float type, default is None.
+ factor: Values are of the float type, default is None.
+ offset: Values are of the float type, default is None.

The file_name is used for internal referencing. With the header_line the is specified in which Propti searches the column labels. 
To read data from the columns of a CSV-file labels need to be specified as string. 

The header_line is uesd to specify which line of the CSV-file contains the column labels. It follows the pandas library rules, since pandas is working in the background. 

Basic calculation on the data can be performed by using factor (multiplication) or offset (addition/substraction). However, it might be useful to pre-process data to deal with more sophisticated procedures.

#### Relation

Relation is used to provide the algorithm with information on which model data series is connected to which experimental data series. Its constructor knows  three different attributes:

+ x_def: Values are of the numpy array type, default is None.
+ model: Values are of the DataSource type, default is None.
+ experiment: Values are of the DataSource type, default is None.

It is possible to set a definition range for both data sources. This describes which part of the whole data series shall be used in the inverse modeling process. This option could be helpful when for example the simulation needs to run for some time to reach a steady state and the user wants to omit this phase.

Furthermore, the DataSource objects need to be provided for which the connection shall be made.

For reading in data, Relation provides a general method read_data. The user needs to provide the path to the file's location and name.

The map_to_def method is used to pre-process data from the data sources. Up to now only averaging is possible, which will calculate the average between multiple data series of one experimental setup (repetitions), if provided. 
It can either return the full array or its length.

#### SimulationSetup

SimulationSetup collects and combines the different information that defines how a simulation shall be set up. This comprises some meta information, paths and file names, parameters, relations between data sets and simulation model. Its constructor knows eight attributes:

+ name: Values are of the string type, **necessary input**.
+ work_dir: Values are of the string type, default is None.
+ model_template: Values are of the string type, default is None.
+ model_input_file: Values are of the string type, default is 'model_input.file'.
+ model_parameter: Values are of the string type, default is ParameterSet().
+ model_executable: Values are of the string type, default is None.
+ execution_dir: Values are of the string type, default is None.
+ relations: Values are of the string type, default is None.

The simulation setups need to receive a name to have them able to be referenced. 

A path to a working directory needs to be specified. There, the data will be copied to, in a later step. A parameter to store the directory for execution of the simulations is present, as well but filled by the code with temporary directory names. File names are used for referencing the model_template and the model_input_file. Furthermore, parameter sets and relations need to be provided, as described above. They also contain information on which simulation software to be used.

SimulationSetup has a method to transform its content into a string and print it, ordered neatly.

#### SimulationSetupSet

SimulationSetupSet is used to store multiple objects of SimulationSetup. This makes it possible to run inverse modeling processes across different simulation setups for the same parameter set, e.g. when a materials is subjected to different tests. Its constructor knows two attributes:

+ name: Values are of the string type, default is None.
+ setups: Values are of the list type, default is None.

The name is used for internal referencing. Different simulation setups are collected in a list.

The object can return its length, different items it contains or transform its content into a string and print it in a neatly fashion.
New SimulationSetup objects can be appended to this set.

### Propti Monitor

This is a collection of functions to perform basic monitoring of the optimisation process. They are set up to work in concert with the pickle objects Some of them are demonstrated in the script propti_analyse.py.