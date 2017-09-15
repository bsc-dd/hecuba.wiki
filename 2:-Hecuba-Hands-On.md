# Hecuba Hands-On

Now that you have checked the first tutorial about the basics of Hecuba, we can get our hands dirty in trying to transform a classic python application into an Hecuba-powered application. We have chosen a wordcount application:
```python
import re

f = open('text.txt', 'r')
wordcount = {}
for line in f:
    line = line.replace('\n', '')
    words = re.split(r'[,;:\.\(\)\[\] ]+', line)
    for word in words:
        wordcount[word] = wordcount.get(word, 0) + 1
```
It uses this file as input (text.txt):
```
bla bla1 bla2:bla3,bla4
bla5;bla6.bla7(bla8)bla9
bla9
bla1;bla2
```
Now we start by creating a class that will be the bridge between local memory and Cassandra:
```python
import re
from hecuba.hdict import StorageDict


class TextClass(StorageDict):
    '''
    @TypeSpec <<int>,str>
    '''

f = open('text.txt', 'r')
my_text = TextClass()
for line in f:
    line = line.replace('\n', '')
    words = re.split(r'[,;:\.\(\)\[\] ]+', line)
    for word in words:
        my_text[word] = my_text.get(word, 0) + 1
```
Now we can persist the data from the text file before writing it into the class instance by setting the name when creating the instance...:
```python
import re
from hecuba.hdict import StorageDict


class TextClass(StorageDict):
    '''
    @TypeSpec <<str>,int>
    '''

f = open('text.txt', 'r')
my_text = TextClass('my_app.tutorialtext')
for line in f:
    line = line.replace('\n', '')
    words = re.split(r'[,;:\.\(\)\[\] ]+', line)
    for word in words:
        my_text[word] = my_text.get(word, 0) + 1
```
... or after inserting data in the instance by calling the *make_persistent* method with a name:
```python
import re
from hecuba.hdict import StorageDict


class TextClass(StorageDict):
    '''
    @TypeSpec <<str>,int>
    '''

f = open('text.txt', 'r')
my_text = TextClass()
for line in f:
    line = line.replace('\n', '')
    words = re.split(r'[,;:\.\(\)\[\] ]+', line)
    for word in words:
        my_text[word] = my_text.get(word, 0) + 1
my_text.make_persistent('my_app.tutorialtext')
print "my_text:", my_text
```
This is how data is stored in Cassandra:
```
cqlsh> SELECT * FROM my_app.tutorialtext ;

 key0 | val0
------+------
 bla9 |    2
 bla4 |    1
 bla6 |    1
 bla8 |    1
  bla |    1
 bla1 |    2
 bla2 |    2
 bla3 |    1
 bla7 |    1
 bla5 |    1

(10 rows)
```
And this is how data is printed in python:
```python
my_text: {u'bla9': 2, u'bla8': 1, u'bla1': 2, u'bla3': 1, u'bla2': 2, u'bla5': 1, u'bla4': 1, u'bla7': 1, u'bla6': 1, u'bla': 1}
```