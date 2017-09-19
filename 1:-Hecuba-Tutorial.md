# Introduction
The following tutorial is intended to give you a solid foundation in how to use Hecuba.
At first, Hecuba may seem daunting, complex and scary. It is actually quite simple and intuitive (once you understand what is going on that is), and once you work through the following sections you will understand what is going on.

## Outline
This Hecuba tutorial is divided into 5 main sections. In general I recommend you work through them in order but if you've come here just to learn about a specific Hecuba feature then feel free to just go straight to that one.

**Index**
* [Introduction](#introduction)
    * [Outline](#outline)
    * [Some general house rules](#some-general-house-rules)
    * [Hecuba User Manual](#hecuba-user-manual)
* [1 Importing Hecuba](#1-importing-hecuba)
* [2 Defining the data model](#2-defining-the-data-model)
    * [Defining the data model of an existing class](#defining-the-data-model-of-an-existing-class)
        * [StorageDict data model specification](#storagedict-data-model-specification)
        * [StorageObj data model specification](#storageobj-data-model-specification)
    * [Defining the data model of a new object](#defining-the-data-model-of-a-new-object)
* [3 Instantiating a class that inherits from an Hecuba class](#3-instantiating-a-class-that-inherits-from-an-hecuba-class)
* [4 Initializing a StorageDict attribute with values](#4-initializing-a-storagedict-attribute-with-values)
* [5 Splitting Hecuba data structures](#5-splitting-hecuba-data-structures)
## Some general house rules
- Whenever you see * something * in the tutorial, what this means is that you are to replace this with something useful. Replace the whole thing (including the *). If you see something such as *n* then it usually means replace this with a number.
- Whenever you see -something- this usually means that this something is optional. When you run the command you may put in the something or leave it out.
## Hecuba User Manual
Apart from this tutorial, a Hecuba User Manual is available at <link to Hecuba Manual>. The Manual may solve doubts that you may have while following this tutorial.
# 1. Importing Hecuba
Hecuba brings in an easy way to store data in a persistent DB without many modifications to the code. One of those modifications consists in modifying the user classes so that they can make use of Hecuba code. As the Hecuba User Manual explains, we have currently 2 different classes developed, that create an invisible bridge to the user: StorageObj and StorageDict.

Depending on the data that the user classes have, it will be more convenient to use one or another. If your class works only with a python dictionary, using StorageDict will be enough. If your class has more attributes such as integers, strings or lists, it will be more advisable to use StorageObj.
Once a decision has been made, you will need to import the chosen class.

```python
from hecuba.storageobj import StorageObj
```

```python
from hecuba.hdict import StorageDict
```

Apart from importing the Hecuba class, your class will need to inherit from it.

If you want the user class to obtain the StorageObj functionalities, this is the way to do it:
```python
from hecuba.storageobj import StorageObj

class *UserClassName*(StorageObj, OtherOptionalClassInheritances):
    ...
```
In case that you want the user class to obtain the StorageDict functionalities, this is the way to do it:
```python
from hecuba.hdict import StorageDict

class *UserClassName*(StorageDict, OtherOptionalClassInheritances):
    ...
```
# 2. Defining the data model
## Defining the data model of an existing class
Once the user class inherits from an Hecuba class, there is one more step to do. Although Python is a dynamically typed language, the database that Hecuba uses is not. The types of the data to be stored need to be specified when creating the database tables, and for this you will have to add them to a class commentary. Hecuba will read that class commentary and create the database tables accordingly.

Also, not all attributes of a class need to be stored in the database. In most cases, classes have attributes that are only used internally, and are not relevant to the execution results. If we do not want an attribute to be stored in our database, we will simply not add it to the data model class commentary.

### StorageDict data model specification
So let's start with a class that only uses a python dictionary:
```python
class My_Dict(dict):
    def sum_keys(self, keys):
        message = ''
        for k in keys:
            sum += self[k]
        return sum
my_dict = My_Dict()
my_dict.update({0:'Correct', 1:'Result', 2:'Wrong'})
print my_dict.sum_keys([0,1])
```
We can see that the UserClass dictionary has an integer as a key, and a string as a value. With this information, we will now create the comment that specifies the data model:
```python
from hecuba.hdict import StorageDict

class My_Dict(StorageDict):
    '''
        @TypeSpec <<int>, str>
    '''
    def sum_keys(self, keys):
        message = ''
        for k in keys:
            sum += self[k]
        return sum
my_dict = My_Dict('my_storage')
my_dict.update({0:'Correct', 1:'Result', 2:'Wrong'})
print my_dict.sum_keys([0,1])
```
Note that python dictionaries are key-value stores. As they may have more than 1 key and 1 value, the key fields need to be specified by inserting them in the interior pair of < >:
```python
from hecuba.hdict import StorageDict

class My_Dict(StorageDict, OtherOptionalClassInheritances):
    '''
        @TypeSpec <<int, int>, str, str, int>
    '''
my_dict = My_Dict('my_storage')
my_dict.update({(0,1):('Correct','Result', 2)})
```
### StorageObj data model specification
Now we will work with a class that has several attributes:
```python
from hecuba.storageobj import StorageObj

class ExampleClass(StorageObj, OtherOptionalClassInheritances):
    def __init__(self):
        self.my_dict = {0:'first position'}
        self.my_release = 2017
        self.my_version = '0.1'
```
We can see that the UserClass has a dictionary with an integer as a key, and a string as a value. It also has an integer attribute, and a string attribute. With this information, we will now create the comment that specifies the data model:
```python
from hecuba.hdict import StorageDict

class ExampleClass(StorageDict, OtherOptionalClassInheritances):
    '''
        @ClassField my_dict dict<<int>, str>
        @ClassField my_release int
        @ClassField my_version string
    '''
    def __init__(self):
        self.my_dict = {0:'first position'}
        self.my_release = 2017
        self.my_version = '0.1'
```
Note that the decorators now have a different name from the one used in StorageDicts (ClassField instead of TypeSpec).
### Specifying the field names
The field names of a dictionary in the database can be specified in the data model definition:
```python
from hecuba.hdict import StorageDict

class ExampleClass(StorageDict, OtherOptionalClassInheritances):
    '''
        @TypeSpec <<-field_name:-*field_type*>, -field_name:-*field_type*>
    '''
    def __init__(self):
        self.my_dict = {0:'first position'}
```
Otherwise, the following default names will be used:
* key1, key2, ..., keyM
* val1, val2, ..., valN

Although names are not mandatory, it is recommended to use them as when iterating through dictionaries, returned values are labeled by their names.
## Defining the data model of a new object
Besides adding Hecuba functionalities to existing user classes, we can directly create our own StorageDicts. To do this, we will need to specify the data model of these persistent objects in their signature.
```python
*StorageDictName* = StorageDict(*StorageDictNameInDB*,
                                *list_of_key_fields*,
                                *list_of_value_fields*)
```
Let's say we have a dictionary similar to the one used in last section:
```python
my_persistent_storageDict = StorageDict('my_persistent_storageDict',
                                        [('int')],
                                        [('str')])
```
If an object name is given, the object will be persistent. If you don't want the object to be persistent, name should be 'None'.
```python
my_nonpersistent_storageDict = StorageDict(None,
                                           [('int')],
                                           [('str')])
```
Note that names can be add to the dictionary fields, just like in a dictionary-inherited class comment.
# 3. Instantiating a class that inherits from an Hecuba class
Once our class is prepared to be used together with the database, we need to know how to instantiate it. Hecuba classes that are instanced without specifying a name will work as local objects, without having their data stored in the database. In this section we will work with the following class:
```python
from hecuba.hdict import StorageDict

class MyDictClass(StorageDict):
    '''
        @TypeSpec <<int>, str>
    '''
    def __init__(self):
        self.my_dict = {0:'first position'}
```
If you want to instance the class, you need to do it this way:
```python
my_dict_class = MyDictClass(-NameOfClassInDB-)
```
If a name is given, the class will already be persistent, and it's data will be stored in the DB with the given name. Otherwise, all of the class's data will remain in local memory.

Now, you may need your Hecuba class instance which is currently stored in local memory, to be stored in the DB. To do this, you can do it this way:
```python
my_dict_class.make_persistent(*NameOfClassInDB*)
```
In this case the name is mandatory, as the object will be stored in DB.

Keep in mind that if any of your class methods has a name that is the same of a method from the parent class, this will be problematic. For the __init__ method, calling the parent class __init__ method after instantiating your class will solve the problem. 

```python
...
# StorageDict case
my_example_class = ExampleStoragedictClassInitNames()
StorageDict.__init__(my_example_class)
my_example_class.make_persistent(tablename)
...
```
```python
...
# StorageObj case
my_example_class = ExampleStorageObjClassInit()
StorageObj.__init__(my_example_class)
my_example_class.make_persistent(tablename)
...
```
For the rest of the cases, modifying the methods names is the recommended approach.

# 4. Initializing a StorageDict attribute with values
We can initialize a StorageDict from a StorageObj by assigning a python dictionary:
```python
my_class.storage_dict = {-values-}
```
Notice that this can only be done when the StorageDict is a parameter of another object. Assigning a python dictionary to an independent StorageDict object will result with the object becoming a python dictionary (as assignations to variables cannot be overridden as assignations to object attributes).

# 5. Splitting Hecuba data structures
It might be interesting for the user to parallelyze the execution of a method over data stored through Hecuba. To do this, there is the split method:
```python
from hecuba.hdict import StorageDict

def calculate(self, section):
    result = 0
    for key0, val0 in section.iteritems():
        if val0 == 'STOP'
            result += 1
    return result

class My_Dict(StorageDict):
    '''
        @TypeSpec <<int>, str>
    '''

my_dict = My_Dict('my_storage')
final_result = 0
for section in my_dict.split():
    final_result += calculate(section)
```
The split method returns an iterator, so all data from an Hecuba structure is divided in other Hecuba structures, each containing a region of the total data, that can be processed independently. Although this might not be useful for sequential applications, it's almost a need for master-worker architectures.