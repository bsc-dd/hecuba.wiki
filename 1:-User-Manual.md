![image](HecubaLogo.png)


Autonomic Systems and e-Business Platforms group\
Barcelona Supercomputing Center (CNS)

![image](BSC_Logo.jpg)

Introduction
============
Hecuba is a set of tools and interfaces that implement a simple and
efficient access to data stores for big data applications. The current
implementation of Hecuba supports Python applications that store data in
memory, Apache Cassandra or ScyllaDB databases.

![Queen Hecuba was the mother of the prophet
Cassandra](Hecuba.jpg "fig:") ![Queen Hecuba was the
mother of the prophet
Cassandra](HecubaGenealogy.png "fig:")

In this manual, we describe how to implement a Python application using
Hecuba and which are the main features that Hecuba implements to boost
the performance of an application using Cassandra. Hecuba developers can
improve their productivity as Hecuba implements all the necessary code
to access the data. Thus, applications can access data as if it was in
memory and Hecuba translates this code at runtime to access the
underlying storage system. Also, Hecuba implements some optimizations to
favor data locality and to reduce the number of interactions with the
backing storage and thus, to speedup the accesses to data.

Hecuba applications at a glance
===============================
One of the goals of Hecuba is to provide programmers with an easy and
portable interface to access data. This interface is independent of the
type of system and storage used to keep data, enhancing the portability
of the applications. To sum up, using Hecuba the applications can access
data like regular objects stored in memory and Hecuba translates the
code at runtime into the proper code, according to the backing storage
used in each scenario.

The current implementation of Hecuba handles in-memory objects, 
or persistent data storage provided by either ScyllaDB
or Apache Casssandra databases. This chapter guides how to create 
a Python application that uses Hecuba object abstractions to handle data persistence.

We will start by defining a set of classes that represent the persistent data.
The user must inherit from one of the main abstractions provided by Hecuba, thus,
a *StorageObj* or a *StorageDict*.

The StorabeObj allows the user to define persistent attributes, accessed with
the python object protocol. On the other hand, the StorageDict behaves 
like a python dictionary, accepting a key to identify the values. In both cases,
the in-memory and persistent data will be handled transparently.

Next, the user must define the data model with the concrete data types 
that will be stored in a persistent layer. The specification is written 
as a Python comment, and the structure differs if we inherit from a *StorageObj* 
or a *StorageDict*. For instance, to define a set of attributes we will use the `@ClassField` 
with a *StorageObj*, and to define a dictionary the `@TypeSpec` with a *StorageDict*.




```python
from hecuba import StorageObj
import numpy as np

class Dataset(StorageObj):
    '''
    @ClassField author str
    @ClassField open_access bool
    @ClassField injected_particles int
    @ClassField geometry numpy.ndarray
    '''
```


The user data model expresses that there will be four attributes which must be 
stored onto the persistent layer, for each instance of the class. Also, by adding different `@ClassField` 
the user can define any number of persistent attributes. Once the class is defined, 
the application can instantiate as many objects as needed. On the other hand, 
we can have a *StorageDict* to store the some persistent results with the following definition:


```python
from hecuba import StorageDict

class Results(StorageDict):
    '''
    @TypeSpec dict <<particle_id:int, step:float>, x:double, y:double, z:double>
    '''

experiment = Results("breathing.results")
```



And by mixing both definitions we can write a small application. Note that the `Dataset` class 
has an attribute `particles` referencing the class `ParticlesPositions`.



```python
from hecuba import StorageObj, StorageDict
import numpy as np



class ParticlesPositions(StorageDict):
    '''
    @TypeSpec dict <<particle_id:int>, x:double, y:double, z:double>
    '''


class Dataset(StorageObj):
    '''
    @ClassField author str
    @ClassField open_access bool
    @ClassField injected_particles int
    @ClassField geometry numpy.ndarray
    @ClassField particles ParticlesPositions
    '''


dt1 = Dataset("breathing.case235")

dt1.author = "BSC"
dt1.open_access = True
dt1.injected_particles = 250000
dt1.geometry = np.load("./geom_file.npy")

for part_id in range(dt1.injected_particles):
    dt1.particles[part_id] = list(np.random.random_sample(3,))


```


By passing a name of type `str` to the initializer of a Hecuba class instance, the object becomes persistent and sends the data 
to the persistent storage. Said name will act as an identifier for its data and other objects created with 
the same name will access the same data. In this way, if we pass a name which was previously used to 
create an object we will retrieve the previously persisted data. 

Initializing an instance of an hecuba class without a name results in a regular in-memory object. 
However, its data can be persisted at any moment by calling the instance method *make\_persistent*, 
provided and implemented by all Hecuba classes. This method expects a `str` name, in the same way the initializer did, 
and will be used to identify the data in the future. This method will send the data to the data store, 
mark the object as persistent, and, future accesses will access the data store if deemed necessary.


```python
class ParticlesPositions(StorageDict):
    '''
    @TypeSpec dict <<particle_id:int>, x:double, y:double, z:double>
    '''

r=ParticlesPositions()

r.make_persistent("OutputData")
```

The basics
==========

In this chapter we describe in detail the interface provided by the 
*StorageObj* and *StorageDict*. We also illustrate how the supported 
data types and operations can be applied.

Supported Data Types and Collections
-------------------


### Immutable types supported:

#### Data types

* `str`, `bool`, `decimal`, `float`, `int`,  `blob`, `tuple`, `float`, `buffer`.
* `double` floating point numbers will be stored as double precision numbers.
* `counter` supported in StorageObj only. Guarantees atomicity at a performance penalty.

#### Collections

* `numpy.ndarray`.
* `frozenset` supported in StorageObj only.


### Mutable collections supported:

* `dict`.
* `set` Subject to restrictions, supported only by StorageDict (development underway).
* `list` to goup a set of values for a given key in a StorageDict. E.g. `dict[0] = [1,2,3]`.


Hecuba Data Classes
-------------------

### Storage Object

The *StorageObj* is the simplest abstraction provided by Hecuba. It acts like 
a `namedtuple`, or a `dataclass`, where the user can define attributes and access them.
However, in this case, the user can choose which attributes will be persisted to the 
data store.

To declare instances of the StorageObj, the user first needs to define a class inheriting from 
the *StorageObj* as well as define the data model of the persistent attributes. The format of 
the data model is a Python comment with one line per attribute. Each line must start with the keyword
*@Classfield* and continue with the name of the attributes and its data type specification.

```python
class ClassName(StorageObject):
    '''
    @ClassField attribute_name attribute_type
    '''
```

For example, the following code shows the definition of a class containing an attribute of type integer.

```python
class MyClass(StorageObj):
    '''
    @ClassField MyAttribute_1 int
    '''
```


When the user needs to use collections as attributes, the syntax needs to be further elaborated.
For example, to define a Python dictionary it is
necessary to specify the type of the keys and the type of the values. In
this case, after the attribute type we can find the rest of the
specifications within angular brackets.

```python
class ClassName(StorageObj):
    '''
    @ClassField attribute_name attribute_type <attribute_type_specification>
    '''
```

For example, the following code adds a dictionary
attribute: the key is of type `Integer` and the value a `str`.

```python
class MyClass(StorageObj):
    '''
    @ClassField MyAttribute_1 int
    @ClassField MyAttribute_2 dict <int, str>
    '''
```

Each additional level required to complete a specification type can be
added within angle brackets. For example, the following code adds the specification of a dictionary that
has a key of type tuple, which is composed of an `Integer` and a
`str`, and that has a value of type `Integer`.

```python
class MyClass(StorageObj):
    '''
    @ClassField MyAttribute_1 int
    @ClassField MyAttribute_2 dict <int, str>
    @ClassField MyAttribute_3 dict <<int, str>, int>
    '''
```

Attributes of type `dict` allow the programmer to assign a name
to each component of the dictionary (keys and values). These names can
help users to give semantic meaning to the data, for instance when accessing the results
of a dictionary or when exploring the persistent data with external tools.


```python
class MyClass(StorageObj):
    '''
    @ClassField MyAttribute_1 int
    @ClassField MyAttribute_2 dict <int, str>
    @ClassField MyAttribute_3 dict <<int, str>, int>
    @ClassField MyAttribute_4 dict <<mykey1:int, mykey2:str>, myvalue:int>
    '''
```


### Storage Dictionary
The *StorageDict* abstracts the underlying data model and exposes the 
user interface of a python `dict`. The mechanism to create instances of a *StorageDict* 
is the same as the *StorageObj*. A class that inherits from the *StorageDict* must be defined,
and an annotation describing the data model of the keys and values added.

The data model definition must start with
the keyword *@TypeSpec* and continue with the type of the keys, and the values.

```python
class ClassName(StorageDict):
    '''
    @TypeSpec dict <<keys_specification>values_specification>
    '''
```

For example, the following code shows the definition of a
dictionary with one key of type `Integer` and a `str` value.

```python
class MyClass(StorageDict):
    '''
    @TypeSpec dict<<int>, str>
    '''
```

Also, 
the user can set names to the keys and values to give semantic meaning. It might be 
desirable to access the results of a dictionary by their name, 
or when exploring the persistent data with external tools.

```python
class MyClass(StorageDict):
    '''
    @TypeSpec dict<<mykey1:int>, myvalue:str>
    '''
```

Additional keys or values can be added to a *StorageDict* definition.

```python
class MyClass(StorageDict):
    '''
    @TypeSpec dict<<mykey1:int, mykey2:str>, myvalue1:int, myvalue2:int, myvalue3:str>
    '''
```




#### Sets inside a StorageDict


The usage of sets is a bit restricted. When they a set is used in a StorageDict, the persistent object cannot have more attributes than a single set. The set contains all the persistent storage funcionalities for sets, for example:

```python
from hecuba import StorageDict
class DictWithSet(StorageDict):
    '''
    @TypeSpec dict<<k1:str, k2:int>, s1:set<int>>
    '''
    
my_data = DictWithSet("my_app.my_data")
my_data["1", 1] = {1}
my_data["2", 2] = {1, 2, 3}
my_data["2", 2].remove(2)
other_data = DictWithSet("my_app.other_data")
other_data["2", 2] = my_data["2", 2].union(my_data["1", 1])
for key, set_value in other_data.iteritems():
    if not set_value.contains(2):
        other_data[key].add(2)
```

### Cross-class referencing

A previously defined class can be referenced in the definition of a newer class. For instance,
a custom StorageObj can have an attribute of type "MyClass", and the latter, be a custom class that inherits
from a StorageObj or StorageDict.

The same is possible the other way around, a StorageDict can have as value(s) other StorageDicts or StorageObjs.
In order to do so, the programmer needs to specify the data model of both:

```python
# file is named classes.py
from hecuba import StorageDict, StorageObj
class MyObj(StorageObj):
    '''
    @ClassField a int
    @ClassField b str
    '''

class MyDict(StorageDict):
    '''
    @TypeSpec dict<<key:int>, my_obj:classes.MyObj>
    '''
    
my_dict = MyDict("my_app.my_data")
obj1 = MyObj()
obj1.a = 2
obj1.b = "hello"
my_dict[0].my_obj = obj1
```
Hecuba provides two different constructors to instantiate classes that
inherit from *StorageObj*s and *StorageDict*s. The first one is to instantiate new objects that have
no persistent data associated, and data will be kept in-memory until the instance method *make\_persistent* is called.

The second constructor is to instantiate objects that will make use of the persistent storage.
In this case, the constructor receives a string as the parameter, which is the
identifier of the data inside the data store (Hecuba checks if there
already exists persistent data with that identifier, and if it doesn’t
exist Hecuba creates it). Hecuba allows to deal with hierarchical
namespaces and to specify several levels of the hierarchy with just one
identifier. For example, directory name and file name, in the case of
file systems, or keyspace name and table name, in the case of Apache
Cassandra. The format of the identifier specifies that a dot must
separate the identifiers of each level in the namespace. If the identifier does not contain a dot then
Hecuba interprets that the identifier refers just to the name in the
lowest level in the namespace hierarchy (there are default values for
the rest of the components to identify the data that the user can
configure through environment variables, see section [Hecuba configuration parameters](https://github.com/bsc-dd/hecuba/wiki/User-Manual#Hecuba_configuration_parameters))



```python
o1=MyClassName()

o2=MyClassName("Table")

o3=MyClassName("Keyspace.Table")
```

From the point of view of the programmers, both objects with persistent
data and objects without persistent data are accessed in the same way:
like regular Python objects. However, Hecuba intercepts all accesses to
a *StorageObj* or a *StorageDict* and executes the suitable code to
refer to the involved data. Notice that some accesses to persistent data
may be solved without accessing the data store because Hecuba implements
a cache to keep recently used persistent data and thus, save accesses to
the data store.

```python
o1=MySOClass()               # instantiation of an object without persistent data
o1.MySOClassDict[0]=1        # access to a regular Python object in memory
value1=o2.MySOClassDict[0]   # access to the data store to retrieve the data
value2=o2.MySOClassDict[0]   # access to Hecuba cache in memory
o2=MySOClass("Table")        # instantiation of persistent object
o2.MyAttribute=2             # saved to Hecuba cache in memory, to be stored in the database later
```



Methods for Iterating 
---------------------

In order to support data partitioning, Hecuba classes implement the
method *split*. This method returns an iterator of partitions, where
each partition is a part of the base object.

Partitiong of a dataset was introduced to support the implementation of data-driven distributed
applications: developers can define parallel tasks each of them working
on one of these chunks of data. Hecuba supports an additional level of
iteration that allows iterating over each of these partitions (see Figure 1).

![Methods for iterating.](HecubaIterators.png)

-   **Iterating over *StorageDicts***: The *split* method implemented by the *StorageDict* returns an iterator over
    partitions of it. The current criteria to create the partitions
    (which are in fact other StorageDicts assigned to subsets of the
    original StorageDict data) is oriented to favor the load balancing
    between processors and to enhance data locality. Thus, the partition
    is considered the unit of work and the *split* method creates enough
    partitions to facilitate a balanced work assignment between
    processors. Currently, the number of partitions is a parameter that
    the user can configure to tune the load balancing (see section
    [Hecuba configuration parameters](https://github.com/bsc-dd/hecuba/wiki/User-Manual#hecuba_configuration_parameters)). As part of our future work, we plan to automate
    the calculation of this value. To enhance data locality, Hecuba
    takes into account the location of all data across the distributed
    storage system and assigns to each partition only data that resides
    on the same node. This way the task scheduler has the opportunity to
    consider data location as a factor when taking task assignment
    decisions.

```python
for sd_partition in so.sd.split():      # Split Iterator
    # Here we'll have access to each partition of the StorageDict
for key in sd_partition.keys(): # Regular Iterator
    do_something(key)
```

-   **Iterating over partitions**: To iterate over data in a partition,
    Hecuba implements the following iterators.

```python
for key in partition:
    #here we'll have access to each of the keys of the block
for key in partition.keys():
    #here we'll have access to each of the keys of the block
for key in partition.values():
    #here we'll have access to each of the values of the block
for key,value in partition.iteritems():
    #here we'll have access to each of the keys and values of the block
```
    Notice that these methods are the same that Python provides for
    iterating over dictionaries.

-   **Iterating over *StorageObjs***: Similar to iterating over
    StorageDicts, we can use the method *split* for a StorageObj. This will create an Iterator over partitions of
    it (in this case, partitions are StorageObjs). Each partition will
    have the same StorageDicts that the original StorageObj has, but
    each of them containing a chunk of its data.

```python
for so_partition in so.split():         # Split Iterator
    # Here we'll have access to each partition of the StorageObj
for key in so_partition.sd1.keys(): # Regular Iterator
    do_something(key)
for key in so_partition.sd2.keys(): # Regular Iterator
    do_something(key)
```


Deleting data from the data store
---------------------------------

In order to delete a *StorageObj* or a *StorageDict* from the data
store, Hecuba provides the method *del_persistent*. This method deletes
all data and meta-data associated to the specified object.

```python
o1.o1dict.del_persistent()
o1.del_persistent()
```

Hecuba Deployment
=================

The first step is to download the source code from the following
repository:\
https://github.com/bsc-dd/hecuba.
To deploy an Hecuba application, the user needs to make sure the folders
and directories of the Hecuba application follow the structure presented
here:

-   main folder: contains the following files and sub-folders:

    -   **README.md**: helpful information for the installation and
        execution.

    -   **setup.py**: Hecuba installer.

    -   **requirements.txt**: requirements needed by Hecuba.

    -   **hecuba_py** folder: contains the Hecuba python code. Should not
        be modified by users.

    -   **hecuba_core** folder: contains the Hecuba C++ code. Should not be modified by users.

    -   **tests** folder: contains the Hecuba tests. Should not be
        modified by users.
        

Support to automatic parallelization: PyCOMPSs
==============================================

COMPS Superscalar is a framework which aims to ease the development and
execution of applications for distributed infrastructures, such as
Clusters, Grids and Clouds. This framework implements several bindings
to support applications written in different languages. COMPSs runtime
exports an interface to implement some optimizations regarding the data
storage that for example can be used to enhance data locality. Here we
only introduce the main features implemented by Hecuba to interact with
COMPSs and, in particular, with the Python binding (from now on,
PyCOMPSs); more Documentation about this can be found in the [COMPSs
Manual](http://compss.bsc.es/releases/compss/latest/docs/COMPSs\_User\_Manual\_App\_Development.pdf).

Tasks in PyCOMPSs
-----------------

PyCOMPSs allow programmers to indicate that a particular function can be
executed in parallel using a decorator just before the definition of the
function, and this way the function will be treated as a task to be sent
to a computing node.

The following code shows an example of an Hecuba task used by
PyCOMPSs. As a parameter of the task, the user must specify the type of
data returned (if any). In this case, partialResult is a Python
dictionary.

```python
@task(returns = dict)
def wordcountTask(partition):
    partialResult = {}
    for word in partition.values():
        if word not in partialResult:
            partialResult[word] = 1
        else:
            partialResult[word] = partialResult[word] + 1
    return partialResult
```

Data Locality using PyCOMPSs
----------------------------

When a function is called in parallel using PyCOMPSs, this function will
be called from all the workers (nodes) from the server, using each one a
different partition of data. COMPSs will call a function called
’getLocations’, which will obtain the Cassandra node that has the needed
partition to run from each worker, and the information will be sent from
that Cassandra node to that worker (see Figure 2).

![Data locality.](DataLocalityBig3.png)

Requirements to use Hecuba with PyCOMPSs
----------------------------------------

The first thing that a programmer needs to do is to install the COMPSs
runtime and the PyCOMPSs binding (PyCOMPSs is available at https://www.bsc.es/research-and-development/software-and-apps/software-list/comp-superscalar/downloads). To make an Hecuba application use
PyCOMPSs the programmers have to make sure to add the folders and
directories following the next structure:

- launch.sh is the script to launch a PyCOMPSs application.
- The storage folder contains:
- api.py implements the interface that enables PyCOMPSs to deal with
objects managed by Hecuba, it shouldn’t be modified.
- \_\_init\_\_.py is empty, but needed to import all other files.
- StorageItf.jar implements the interface that enables COMPSs exploit
the information about the data storage. The command to execute the
application has a parameter to specify the name and location of this
file.

Then install Hecuba as explained in the Readme.md file, start a Cassandra cluster 
and configure the environment variables as described in [Wiki Launch Hecuba](https://github.com/bsc-dd/hecuba/wiki/1:-User-Manual#how-to-execute).


How to execute
==============

Sequential applications
-----------------------

To run a sequential application using Hecuba is really simple after the requierements have been satisfied.
We just need to execute the application with python, and it will use the configured data store: 

   
    python myApp.py
   

Parallel applications 
---------------------

To run a parallel Hecuba application using PyCOMPSs you should execute a bash script like the following one:

 
    #!/bin/bash

    export APPPATH=$HOME/appl_dir

    $HOME/COMPSs_directory/launch_compss \
    --classpath=$APPPATH/storage/StorageItf.jar \
    --lang=python \
    $APPPATH/myApp.py
   

Hecuba Configuration Parameters
-------------------------------

There are several parameters that can be defined when running our
application through environment variables. They allow defining the 
communication with the data store or tune the Hecuba for performance gains.

General Hecuba variables:

-   CONTACT\_NAMES: list of the Storage System nodes separated by a
    comma
    (text, default ’localhost’, example ’node1, node2, node3’)

-   NODE\_PORT: Storage System listening port 
    (integer, default 9042)

-   EXECUTION\_NAME: Default name for the upper level in the app
    namespace hierarchy 
    (string, default ’my\_app’)

Variables to tune Hecuba:

-   NUMBER\_OF\_BLOCKS: Number of partitions in which the data will be
    divided for each node (integer, default 1024)

Cassandra configuration variables:

-   REPLICATION\_STRATEGY: Strategy to follow in the Cassandra database\
    (string, default ’SimpleStrategy’)

-   REPLICA\_FACTOR: The amount of replicas of each data available in
    the Cassandra cluster (integer, default 1)


# 2: Hecuba Hands On

## 2.1: Application using numpy ndarrays
We are going to implement a simple program that initializes a numpy ndarray and then calculates the average and the standard deviation. The following code performs this task using regular python code with variables stored in memory:

```python
#file initializeNumbers.py
import numpy as np
if __name__ == '__main__':
    numbers=np.random.rand(10)
    avg=np.average(mynumbers)
    stdev=np.std(mynumbers)
       
```
If we want the numbers and calculations to be persistent and be able to access with other applications, the first thing to do is to define the data model. In this simple case we can define a class containing the numpy ndarray and the calculations. This class should inherit from the StorageObj class in order to use the persistency methods provided by Hecuba. The only code that is mandatory is to specify the type for each attribute in the class. 

```python
from hecuba.storageobj import StorageObj

class dataClass(StorageObj):
    '''
    @ClassField numbers numpy.ndarray  #numbers is a numpy ndarray, it is not necessary to specify the shape
    @ClassField avg double             #avg is a double
    @ClassField stdev double           #stdev is a double
    '''
    pass
```
Now the only difference with the regular python main program is that we need to instantiate the object and to indicate its identifier in the storage. This is done through the following sentence:

```python
myObj=dataClass("Mynumbers")
```
The final version of the code using hecuba is

```python
#file intializeNumbersHecuba.py
import numpy as np
from dataClass import dataClass
if __name__ == '__main__':
    myObj=dataClass("Mynumbers")
    myObj.numbers=np.random.rand(10)
    myObj.avg=np.average(mynumbers)
    myObj.stdev=np.std(mynumbers) 
```

To test this code it is necessary to have available a Cassandra cluster, because Cassandra is the backing storage that we are using to provide the data persistency (it is possible to use a Cassandra configured on just one node). Moreover, we should set the environment variables NODE_PORT and CONTACT_NAMES (if they are not set,  they are initialized with the values from the default configuration file provided with the Cassandra distribution). NODE_PORT should contain the native transport port (the port used to communicate Cassandra with native clientes) and CONTACT_NAMES should contain the nodes that we want to use as entry points in the Cassandra cluster. Thus, if we have set up a Cassandra cluster with the default configuration, we can execute this code with the command:
```
   python intializeNumbersHecuba.py
```
Now we can execute a separate program that for example checks the numbers stored and the average computed before. This code should:
* Instantiate an object using the identifier assigned in the previous example:
```python
myObj=dataClass("Mynumbers")
```
* And then just access the attribute that contains the value we are interested on. For example:
```python
print "Average: ", myObj.avg
```
Thus, the final code of the program is:
```python
from dataClass import dataClass
if __name__ == '__main__':
   myObj=dataClass("MyNumbers")
   print "My numbers are: ", myObj.numbers
   print "And the average is: ", myObj.avg 
```

## 2.2: WordCount
In this section we are going to implement a simple word count application. The input data will be a dictionary of lines: the key will be the number of line and the value will be the line (a list of words separated by a blank space character). And the output will be another dictionary: the key will be the word and the value the number of occurrences of that word. We are going to implement two different versions: a sequential one and a parallel one. In order to facilitate the parallelization of the code, we are going to structure the sequential version following a map-reduce scheme.
# Data model
We can implement in a file named words.py the definition of a persistent dictionary for the input data:
```python
from hecuba.hdict import StorageDict
class Words(StorageDict):
   '''
   @TypeSpec <<int>,str>
   '''
   pass
```
And in the file result.py the definition of a persistent dictionary for the output data:
```python
from hecuba.hdict import StorageDict

class Result(StorageDict):
    '''
    @TypeSpec <<str>,int>
    '''
    pass
```
# Sequential version

To facilitate the parallelization of the application, we are going to partition the input data into blocks and count the occurrence of each word on each block (wordcount function) and then merge the partial results into a persistent dictionary (mergeResult function). 
The input parameter of the wordcount function is a block of persistent data (a portion of the persistent dictionary) and the result is an in-memory dictionary with the number of instances of each word in that block. 
```python
#block is a portion of a persistent dictionary
def wordcount(block):
   pos=0
   #partial is a regular in-memory dictionary
   partial={}
   for l in block.values():
      words_list=l.split(' ')
      for w in words_list:
          partial[w]=partial.get(w,0) + 1     
   return partial
```
Function mergeResults merge all these in-memory dictionaries into just one persistent dictionary with the final result of the application. 
```python
# partial is a regular in-memory dictionary and result is a persistent dictionary
def mergeResults(partial, result):
   for word,instances in partial.items():
      result[word]=result.get(word,0)+instances
```
The main function just need to instantiate both persistent dictionaries, input and output data, split the input data into blocks and then invoke the wordcount function and the mergeResults function for each block. Following we show the final code of the application:

```python
from words import Words
from result import Result

def wordcount(block):
   pos=0
   #partial is a regular in-memory dictionary
   partial={}
   for l in block.values():
      words_list=l.split(' ')
      for w in words_list:
          partial[w]=partial.get(w,0) + 1     
   return partial

def mergeResults(partial, result):
   for word,instances in partial.items():
      result[word]=result.get(word,0)+instances

if __name__ == "__main__":
   mybook = Words("MyBook") 
   result = Result("Instances") 
   partialResults = {}
   #the split method of a StorageDict partitions it into blocks
   for ind,block in enumerate(mybook.split()):
      partialResults[ind] = wordcount(block, mybook)
      mergeResults(partialResults[ind], result)
```
We are assuming that the persistent dictionary "MyBook" exists and contains the data in the desired format and that the persistent dictionary "Instances" is empty.

If you want to test this application you can execute the following python script to initialize "MyBook". The input data should be a file name containing lines of words separated by a blank space character:
```python
#script to load "MyBook"
import sys
from Words import Words


if __name__ == '__main__':
   if (len(sys.argv) != 2):
      print "Usage: python loadWords.py filename"
      sys.exit()

   filename=sys.argv[1]
   myWords = Words()
   myWords.make_persistent("MyBook")
   i=0
   with open(filename) as f:
      for line in f:
         myWords[i] = line.replace("\n","") #just to delete the new line character at the end of each line
         i=i+1
```

# Parallel version

We are going to parallelize this simple application using PyCOMPSs, which is the python binding for the COMPSs runtime. The only modification required is to indicate which functions have to be executed in parallel, using the annotation @task() in the line before the function definition. To enable PyCOMPSs to manage the dependencies between the different tasks, it is necessary to specify the type of those parameters causing dependencies (please, refer to the [PyCOMPSs manual](http://compss.bsc.es/releases/compss/latest/docs/COMPSs_User_Manual_App_Development.pdf?tracked=true) to get more details about this programming model and the underlying runtime).
The parallel version of the WordCount application is the following:
```python
from words import Words
from result import Result
from pycompss.api.task import task

@task(returns = dict)
def wordcount(block, mybook):
   pos=0
   partial={}
   for l in block.values():
      words_list=l.split(' ')
      for w in words_list:
          partial[w]=partial.get(w,0) + 1
      
   return partial

@task()
def mergeResults(partial, result):
   for word,instances in partial.iteritems():
      result[word]=result.get(word,0)+instances

if __name__ == "__main__":
   mybook = Words("MyBook")
   result = Result("Instances")
   partialResults = {}
   for ind,block in enumerate(mybook.split()):
      partialResults[ind] = wordcount(block, mybook)
      mergeResults(partialResults[ind], result) 
```
To execute this application it is necessary to install the COMPSs runtime. The COMPSs runtime defines an interface that allows enhancing data locality when using StorageObj or StorageDict objects. Hecuba implements this interface encapsulated in a jar file provided with the Hecuba code. Notice that this data locality enhancement is entirely transparent to the programmer that only needs to add the jar file with the interface to the CLASSPATH environment variable or to specify it as one of the parameters of the application launching script. There are several options to execute a PyCOMPSs application, the following command will execute the application in the local node:

```
path_to_compss/launch_compss --classpath=path_to_hecuba_jar wordcount.py
```

Please refer to the [COMPSs installation manual](http://compss.bsc.es/releases/compss/latest/docs/COMPSs_Installation_Manual.pdf?tracked=true) to get assistance on how to download and install the COMPSs runtime. And to the [Application execution guide of COMPSs](http://compss.bsc.es/releases/compss/latest/docs/COMPSs_User_Manual_App_Exec.pdf?tracked=true) to check different options to execute and configure a COMPSs application.