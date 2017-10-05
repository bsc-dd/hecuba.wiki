\[H\] ![image](HecubaLogo.png){width="350pt"}

# User Manual

Autonomic Systems and e-Business Platforms group\
Barcelona Supercomputing Center (CNS)\

\[H\] ![image](BSC_Logo.jpg){width="100pt"}

Introduction
============

Hecuba is a set of tools and interfaces that implement a simple and
efficient access to data stores for big data applications. The current
implementation of Hecuba supports Python applications that store data in
memory or in Apache Cassandra database.

\[H\] ![Queen Hecuba was the mother of the prophet
Cassandra](Hecuba.jpg "fig:"){width="80pt"} ![Queen Hecuba was the
mother of the prophet
Cassandra](HecubaGenealogy.png "fig:"){width="370pt"}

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

The current implementation of Hecuba supports Python applications that
use data stored in memory or Apache Cassandra database. This chapter
guides how to create a Python application that uses Hecuba.

The first step to implementing an application that uses Hecuba to manage
its persistent data is to create the classes that would represent those
persistent data. The only mandatory content for these classes is the
needed to specify the data scheme on the data store, which is the type
of each element. This is a need because to initialize the data store
Hecuba needs to know the data scheme since the beginning of the
execution. As Python is a dynamically typed language, inferring types
from the user code would slow down the initialization of the application
and would complicate the implementation of Hecuba. The specification of
types is indicated using annotations inside Python comments.

These classes have to inherit from the *StorageObj* class, which is the
main abstraction provided by Hecuba. This class encapsulates all the
code that is necessary to store and to access data in a particular data
store.

```python
    from hecuba.storageobj import storageobj

    class Book(StorageObj):
        '''
        @ClassField lines dict <<line_id:int>,text:str>
        '''
```
Once the classes are defined, the code of the application can
instantiate as many objects as needed (see listing
\[code:instantiationA\] and listing \[code:instantiationB\]).
*StorageObj* implements two different constructors.\
The first one instantiates objects that already contain persistent data
(see listing \[code:instantiationA\]). This constructor can receive a
string parameter, which is the identifier of the data in the data store.
Hecuba will translate all accesses to this object into access to the
data store.

    b=Book("TableName")

The second constructor is to instantiate objects in memory (see listing
\[code:instantiationB\]). This constructor does not receive any
parameter and the values assigned to this instance are kept in memory.
Data in these memory objects can become persistent at any moment by
using the method *make\_persistent* implemented by the *StorageObj*
class (see listing \[code:make\_persistent\]). This method receives as
parameter the identifier of the data (a name) and writes into the data
store all the data of the object that is becoming persistent. Also, the
object is marked as persistent, and all the following readings or
insertions of data will be performed on the data store.

    r=Result()

    r.make_persistent("OutputData")

Code in listings \[code:instantiationB+make\_persistent\] and
\[code:instantiationB2\] may look equivalent, but there is an important
difference. The function make\_persistent will not only try to create a
new table in the persistent storage, it will also erase the data in it
in case it already exists.

    r=Result()
    r.make_persistent("OutputData")

    r=Result("OutputData")

To access or to modify the attributes in these objects, the programmer
has to use the regular methods to access objects in Python. For example,
listing \[code:accessA\] shows a line that reads the contents of for a
particular key of dictionary *wordinfo* in object *w*, and a line that
writes on a particular key of dictionary *result* in object *r*.

    line = b.lines[k1]
    r.result[k2] = count

Listing \[seq\_wc\] shows the code of a sequential version of the
wordcount application: it stores in *Result* object the number of
occurrences of each word in *Words*.\

[minipage=\[0.7\][1]{}]{} Main Code

    from app.book import Book
    from app.result import Result

    def wordcountTask(partition, result):
        for line in my_book.lines.itervalues():
            for word in line.split(' '):
                result[word] = result[word] + 1

    if __name__ == "__main__":
        my_book = Book('book')
        result = Result()
        result.make_persistent('result')
        
        wordcountTask(my_book, result)

class definition for Book

    from hecuba.storageobj import storageobj

    class Book(StorageObj):
        '''
        @ClassField lines dict <<line_id:int>, text:str>
        '''

class definition for Result

    from hecuba.storageobj import storageobj

    class Result(StorageObj):
        '''
        @ClassField instances dict <<word:str>, instances:int>
        '''

The basics
==========

In this chapter we describe the current interface implemented by
*StorageObj* and *StorageDict* and the current types supported as well
as the operations supported on these types.

Hecuba Data Classes
-------------------

### Storage Object

Storage Object is the class that contains all the persistent storage
functionalities for data structures. \[clasDefSO\] The programmers need
to define the classes for the objects stored through Hecuba. The only
particularity of these definitions compared to a regular Python class is
that they have to inherit from the *StorageObj* class and that they have
to contain annotations describing the type of each attribute. The rest
of the class can be empty or can contain any definition decided by the
programmer. The format of these annotations is a Python comment with one
line per each attribute. Each line must start with the keyword
*@Classfield* and continue with the name of the attributes and its
specification (see listing \[code:basicclassdef\]).

    class ClassName(StorageObject):
       '''
       @ClassField attribute_name attribute_type
       '''

For example, listing \[ex:basicclassdef\] shows the definition of a
class containing an attribute of type integer.

    class MyClass(StorageObj):
       '''
       @ClassField MyAttribute_1 int
       '''

Those attributes that have structured types may need further
specification. For example, to define a Python dictionary it is
necessary to specify the type of the keys and the type of the values. In
this case, after the attribute type field we can find the rest of the
specifications within angular brackets (see listing
\[code:complex\_attr\_classdef\]).

    class ClassName(StorageObj):
       '''
       @ClassField attribute_name attribute_type <attribute_type_specification>
       '''

For example, listing \[ex:complex\_attr\_classdef\] adds a dictionary
attribute: the key is of type integer and the value is of type string.

    class MyClass(StorageObj):
       '''
       @ClassField MyAttribute_1 int
       @ClassField MyAttribute_2 dict <int, text>
       '''

Each additional level required to complete a specification type can be
added within angle brackets. For example, listing
\[code:dict\_key\_tupleA\] adds the specification of a dictionary that
has a key of type tuple, which is composed of an *integer* and a
*string*, and that has a value of type *integer*.

    class MyClass(StorageObj):
       '''
       @ClassField MyAttribute_1 int
       @ClassField MyAttribute_2 dict <int, text>
       @ClassField MyAttribute_3 dict <<int, text>, int>
       '''

In the case of dictionaries, the programmer can optionally assign a name
to each component of the dictionary (keys and values). These names can
help to users to identify their data in the data store if they use an
external mechanism to access them (for example, some existing tool to
access the data store). In this case the example showed in code
\[code:dict\_key\_tupleA\] will be as listed in listing
\[code:dict\_key\_tupleB\].

    class MyClass(StorageObj):
       '''
       @ClassField MyAttribute_1 int
       @ClassField MyAttribute_2 dict <int, text>
       @ClassField MyAttribute_3 dict <<int, text>, int>
       @ClassField MyAttribute_4 dict <<mykey1:int, mykey2:text>, myvalue:int>
       '''

Currently, Hecuba supports the following types: Integers, Floats,
Strings, Lists, Dictionaries, Tuples.

### Storage Dictionary

The Storage Dictionary is the class that contains all the persistent
storage functionalities for dictionaries. It is useful for cases when a
Storage Object only contains a dictionary, as the code will get simpler.
\[clasDefSD\] As it has already been explained in the previous section,
the programmers need to define the classes for the objects stored
through Hecuba. In order to give python dictionaries the possibility to
be stored persistently, the only particularity of these definitions
compared to a regular Python class is that they have to inherit from the
*StorageDict* class and that they have to contain the annotation
describing the type of each key and value. The rest of the class can be
empty or can contain any definition decided by the programmer. The
format of the annotation is a Python comment. The line must start with
the keyword *@TypeSpec* and continue with the name of the keys and
values and its types (see listing \[code:dictclassdef\]).

    class ClassName(StorageDict):
       '''
       @TypeSpec <dictionary_type_specification>
       '''

For example, listing \[dictclassdef2\] shows the definition of a
dictionary with one key of type int and one value of type string.

    class MyClass(StorageDict):
       '''
       @TypeSpec <<int>, str>
       '''

The programmer can optionally assign a name to each component of the
dictionary (keys and values). These names can help to users to identify
their data in the data store if they use an external mechanism to access
them (for example, some existing tool to access the data store). In this
case the example showed in code \[dictclassdef2\] will be as listed in
listing \[dictclassdef3\].

    class MyClass(StorageDict):
       '''
       @TypeSpec <<mykey1:int>, myvalue:str>
       '''

Additional keys or values can be add to a *StorageDict* class
definition, as shown in \[dict\_key\_tupleB\].

    class MyClass(StorageDict):
       '''
       @TypeSpec <<mykey1:int, mykey2:str>, myvalue1:int, myvalue2:int, myvalue3:str>
       '''

Currently, Hecuba supports the following types: Integers, Floats,
Strings, Lists, Dictionaries, Tuples.

Instantiation and access {#section:Instantiation}
------------------------

Hecuba provides two different constructors to instantiate classes that
inherit from *StorageObj*s and *StorageDict*s. The first one (see
listing \[code:constructors\]) is to instantiate new objects that have
no persistent data associated. The second one (see listing
\[code:constructors2\]) is to instantiate both objects that have no
persistent data and objects that already have persistent data. In this
case, the constructor receives a string as the parameter, which is the
identifier of the data inside the data store (Hecuba checks if there
already exists persistent data with that identifier, and if it doesn’t
exist Hecuba creates it). Hecuba allows to deal with hierarchical
namespaces and to specify several levels of the hierarchy with just one
identifier. For example, directory name and file name, in the case of
file systems, or keyspace name and table name, in the case of Apache
Cassandra. The format of the identifier specifies that a dot must
separate the identifiers of each level in the namespace (see listing
\[code:constructors3\]). If the identifier does not contain a dot then
Hecuba interprets that the identifier refers just to the name in the
lowest level in the namespace hierarchy (there are default values for
the rest of the components to identify the data that the user can
configure through environment variables, see section \[config\_param\])

    my_new_obj1=MyClassName()

    my_new_obj2=MyClassName("Table")

    my_new_obj3=MyClassName("Keyspace.Table")

From the point of view of the programmers, both objects with persistent
data and objects without persistent data are accessed in the same way:
like regular Python objects. However, Hecuba intercepts all accesses to
a *StorageObj* or a *StorageDict* and executes the suitable code to
refer to the involved data. Notice that some accesses to persistent data
may be solved without accessing the data store because Hecuba implements
a cache to keep recently used persistent data and thus, save accesses to
the data store. Listing \[code:access\_translation\] represents how
Hecuba solve some types of accesses.

    o1=MySOClass()               # instantiation of an object without persistent data
    o1.MySOClassDict[0]=1        # access to a regular Python object in memory
    value1=o2.MySOClassDict[0]   # access to the data store to retrieve the data
    value2=o2.MySOClassDict[0]   # access to Hecuba cache in memory
    o2=MySOClass("Table")        # instantiation of an object with persistent data
    o2.MyAttribute=2             # saved to Hecuba cache in memory, to be stored in the
                                 # database later

For a simpler interface, *StorageDict*s can also be instanciated without
a class inheriting from them. In that case, the type specification will
need to be given as parameters of the initialization method, as it can
be seen in listing \[code:constructors4\].

    my_storageDict = StorageDict("SD", [('key', 'int')],[('value', 'str')])

In case that the *StorageDict* needs to be initialized without
persistence, the name field has to be set as None (listing
\[code:constructors5\])

    my_storageDict = StorageDict(None, [('key', 'int')],[('value', 'str')])

Methods for Iterating {#Iteration}
---------------------

In order to support data partitioning, Hecuba classes implement the
method *split* (see listing \[split\]). This method returns an iterator
on the object that for each iteration returns an iterable chunk of data.
This is useful to support the implementation of data-driven distributed
applications: developers can define parallel tasks each of them working
on one of these chunks of data. Hecuba supports an additional level of
iteration that allows iterating on each of these partitions.

\[H\] ![image](HecubaIterators.png){width="250pt"} \[fig:iterators\]

-   **Iterating over *StorageDicts***: The *split* method (see listing
    \[split\]) implemented by the *StorageDict* returns an iterator over
    partitions of it. The current criteria to create the partitions
    (which are in fact other StorageDicts assigned to subsets of the
    original StorageDict data) is oriented to favor the load balancing
    between processors and to enhance data locality. Thus, the partition
    is considered the unit of work and the *split* method creates enough
    partitions to facilitate a balanced work assignment between
    processors. Currently, the number of partitions is a parameter that
    the user can configure to tune the load balancing (see section
    \[config\_param\]). As part of our future work, we plan to automate
    the calculation of this value. To enhance data locality, Hecuba
    takes into account the location of all data across the distributed
    storage system and assigns to each partition only data that resides
    on the same node. This way the task scheduler has the opportunity to
    consider data location as a factor when taking task assignment
    decisions.

    ``` {#split caption="Data" partitioning="" of="" a="" StorageDict="" label="split"}
    for sd_partition in so.sd.split():      # Split Iterator
        # Here we'll have access to each partition of the StorageDict
        for key in sd_partition.iterkeys(): # Regular Iterator
            do_something(key)
    ```

<!-- -->

-   **Iterating over partitions**: To iterate over data in a partition,
    Hecuba implements the iterators shown in listing \[code:Iterators\].
    Notice that these methods are the same that Python provides for
    iterating over dictionaries. As part of our future work, we plan to
    extend the support to iteration with the implementation of other
    Python iteration methods.

                for key in partition:
                    #here we'll have access to each of the keys of the block
                for key in partition.iterkeys():
                    #here we'll have access to each of the keys of the block
                for key in partition.itervalues():
                    #here we'll have access to each of the values of the block
                for key,value in partition.iteritems():
                    #here we'll have access to each of the keys and values of the block
            

<!-- -->

-   **Iterating on *StorageObjs***: Similar to iterating over
    StorageDicts, we can use the method *split* for a StorageObj(see
    listing \[split2\]). This will create an Iterator over partitions of
    it (in this case, partitions are StorageObjs). Each partition will
    have the same StorageDicts that the original StorageObj has, but
    each of them containing a chunk of its data.

    ``` {#split2 caption="Data" partitioning="" of="" a="" StorageObj="" label="split2"}
    for so_partition in so.split():             # Split Iterator
        # Here we'll have access to each partition of the StorageObj
        for key in so_partition.sd1.iterkeys(): # Regular Iterator
            do_something(key)
        for key in so_partition.sd2.iterkeys(): # Regular Iterator
            do_something(key)
    ```

Deleting data from the data store
---------------------------------

In order to delete a *StorageObj* or a *StorageDict* from the data
store, Hecuba provides the method *del\_persistent*. This method deletes
all data and meta-data associated to the specified object (see listing
\[code:delete\_persistent\]).

    o1.o1dict.del_persistent()
    o1.del_persistent()

Hecuba Deployment
=================

The first step is to download the source code from the following
repository:\
https://github.com/cugni/hecuba\
To deploy an Hecuba application, the user needs to make sure the folders
and directories of the Hecuba application follow the structure presented
here (also represented in figure \[hecubaFolders\]):

-   main folder: contains the following files and sub-folders:

    -   **README.md**: helpful information for the installation and
        execution.

    -   **app.py**: user application code that will use Hecuba.

    -   **setup.py**: Hecuba installer.

    -   **requirements.txt**: requirements needed by Hecuba.

    -   **hecuba** folder: contains the Hecuba python code. Should not
        be modified by users.

    -   **hfetch** folder: contains the Hecuba C++ code for the
        prefetcher. Should not be modified by users.

    -   **tests** folder: contains the Hecuba tests. Should not be
        modified by users.

\[H\] ![image](HecubaFilesStructureAlone.png){width="260pt"}

\[hecubaFolders\]

Support to automatic parallelization: PyCOMPSs {#PyCOMPSs}
==============================================

COMPS Superscalar is a framework which aims to ease the development and
execution of applications for distributed infrastructures, such as
Clusters, Grids and Clouds. This framework implements several bindings
to support applications written in different languages. COMPSs runtime
exports an interface to implement some optimizations regarding the data
storage that for example can be used to enhance data locality. Here we
only introduce the main features implemented by Hecuba to interact with
COMPSs and, in particular, with the Python binding (from now on,
PyCOMPSs); more Documentation about this can be found in the COMPSs
Manual[^1].

Tasks in PyCOMPSs
-----------------

PyCOMPSs allow programmers to indicate that a particular function can be
executed in parallel using a decorator just before the definition of the
function, and this way the function will be treated as a task to be sent
to a computing node.\
Listing \[code:PyCOMPSsWC\] shows an example of an Hecuba task used by
PyCOMPSs. As a parameter of the task, the user must specify the type of
data returned (if any). In this case, partialResult is a Python
dictionary.

    @task(returns = dict)
    def wordcountTask(partition):
        partialResult = {}
        for word in partition.itervalues():
            if word not in partialResult:
                partialResult[word] = 1
            else:
                partialResult[word] = partialResult[word] + 1
        return partialResult

Data Locality using PyCOMPSs
----------------------------

When a function is called in parallel using PyCOMPSs, this function will
be called from all the workers (nodes) from the server, using each one a
different partition of data. COMPSs will call a function called
’getLocations’, which will obtain the Cassandra node that has the needed
partition to run from each worker, and the information will be sent from
that Cassandra node to that worker.

\[H\] ![image](DataLocalityBig3.png){width="330pt"}

Requirements to use Hecuba with PyCOMPSs
----------------------------------------

The first thing that a programmer needs to do is to install the COMPSs
runtime and the PyCOMPSs binding [^2]. To make an Hecuba application use
PyCOMPSs the programmers have to make sure to add the folders and
directories following the next structure (it is also presented in figure
\[fig:hecubaFolders2\]):

- launch.sh is the script to launch a PyCOMPSs application.\
- The storage folder contains:\
- api.py implements the interface that enables PyCOMPSs to deal with
objects managed by Hecuba, it shouldn’t be modified.\
- \_\_init\_\_.py is empty, but needed to import all other files.\
- StorageItf.jar implements the interface that enables COMPSs exploit
the information about the data storage. The command to execute the
application has a parameter to specify the name and location of this
file (see listing \[code:exec\_par\_hecuba\]).

\[H\] ![image](HecubaFilesStructurePyCOMPSs.png){width="350pt"}

\[fig:hecubaFolders2\]

How to install
==============

A file named *setup.py* should be present inside the root folder.\
By running the command **python setup.py install** the application will
be installed to the system. However, a more versatile install is
produced by adding **--user** to the previous command which will install
the application in the user space, thus not requiring privileges.\
This procedure will launch a cmake process which builds a submodule of
the application, producing a lot of output, which is completely normal.
It may occur that the compiler picked by Cmake doesn’t support C++11
which will stop the building procedure. In this case, the environment
flags “CC” and “CXX” should be defined to point to the C and C++
compilers respectively and the installing command relaunched. At this
point the installation should proceed and finish without errors.\
Bear in mind that to be able to use Numpy arrays, the Numpy developer
package should be present on the system.

How to execute
==============

Sequential applications {#SequentialExec}
-----------------------

To run a sequential application using Hecuba is really simple. Just get
in the main Hecuba folder and follow the code in listing
\[code:exec\_seq\_hecuba\].

    python myApp.py

Parallel applications {#ParallelExec}
---------------------

To run a parallel Hecuba application using PyCOMPSs it is a little more
complex. We need to use a script to the one in listing
\[code:exec\_par\_hecuba\]

    #!/bin/bash

    export APPPATH=$HOME/appl_dir

    $HOME/COMPSs_directory/launch_compss \
    --classpath=$APPPATH/storage/StorageItf.jar \
    --lang=python \
    $APPPATH/myApp.py

Hecuba Configuration Parameters {#config_param}
-------------------------------

There are several parameters that can be defined when running our
application, using environment variables. The only variable that needs
to be set is the one to specify the application path (APPPATH), the rest
of the variables have a default value and thus, it is optional to set
them. Following we present the different groups that we have
considered:\
General Hecuba variables:

-   APPPATH: path to the main Hecuba application folder\
    (path, must be defined before launching)

-   CONTACT\_NAMES: list of the Storage System nodes separated by a
    comma\
    (text, default ’localhost’, example ’node1, node2, node3’)

-   NODE\_PORT: Storage System listening port\
    (integer, default 9042)

-   EXECUTION\_NAME: Default name for the upper level in the app
    namespace hierarchy\
    (string, default ’my\_app’)

Variables to tune Hecuba:

-   BATCH\_SIZE: Size of the batch. It may have an impact in the
    application performance\
    (integer, default 1)

-   NUMBER\_OF\_BLOCKS: Number of partitions in which the data will be
    divided for each node (integer, default 1024)

Cassandra configuration variables:

-   REPLICATION\_STRATEGY: Strategy to follow in the Cassandra database\
    (string, default ’SimpleStrategy’)

-   REPLICA\_FACTOR: The amount of replicas of each data available in
    the Cassandra cluster (integer, default 1)

Example applications
====================

Sequential application {#SequentialApplication}
----------------------

In figure \[HecubaWordcountCodeCommented\] we see an example of a
sequential application, where all main Hecuba functions that the user
can call are presented (listings \[ex:words\_attr\_classdef\] and
\[ex:result\_attr\_classdef\] show the class files needed).

    from app.words import Words
    from app.result import Result


    def wordcountTask(block):
        partialResult = {}
        for words in block.itervalues():
            parsedWords = words.split(',')
            for word in parsedWords:
                partialResult[word] = partialResult.get(word, 0) + 1
        return partialResult

    def reduceTask(localResults):
        for word, instances in localResults.iteritems():
            result[word] = result[word] + instances


    if __name__ == "__main__":
        words = Words('words')
        result = Result('result')

        localResults = {}
        for ind, block in enumerate(words.wordinfo.split()):
            localResults[ind] = wordcountTask(block)
            reduceTask(localResults[ind], result)

    from hecuba.storageobj import storageobj

    class Words(StorageObj):
        '''
        @ClassField wordinfo dict <<position:int>,wordinfo:str>
        '''

\[H\]

    from hecuba.storageobj import storageobj

    class Result(StorageObj):
        '''
        @ClassField instances dict <<word:str>,instances:int>
        '''

Parallel application
--------------------

Figure \[HecubaWordcountPyCOMPSsCodeCommented\] shows the same
application shown in section \[SequentialApplication\], but we already
use the tool described in chapter \[PyCOMPSs\], PyCOMPSs.

    from app.words import Words
    from app.result import Result
    from pycompss.api.task import task

    @task(returns = dict)
    def wordcountTask(block):
        partialResult = {}
        for words in block.itervalues():
            parsedWords = words.split(',')
            for word in parsedWords:
                partialResult[word] = partialResult.get(word, 0) + 1
        return partialResult

    @task()
    def reduceTask(localResults):
        for word, instances in localResults.iteritems():
            result[word] = result[word] + instances

    if __name__ == "__main__":
        words = Words('words')
        result = Result('result')

        localResults = {}
        for ind, block in enumerate(words.wordinfo.split()):
            localResults[ind] = wordcountTask(block)
            reduceTask(localResults[ind], result)

    from hecuba.storageobj import storageobj

    class Words(StorageObj):
        '''
        @ClassField wordinfo dict <<position:int>,wordinfo:str>
        '''

    from hecuba.storageobj import storageobj

    class Result(StorageObj):
        '''
        @ClassField instances dict <<word:str>,instances:int>
        '''

In this case, the class files are the same as for the application in
section \[HecubaWordcountCodeCommented\].

[^1]: http://compss.bsc.es/releases/compss/latest/docs/COMPSs\_User\_Manual\_App\_Development.pdf

[^2]: it can be downloaded from
    https://www.bsc.es/research-and-development/software-and-apps/software-list/comp-superscalar/downloads
