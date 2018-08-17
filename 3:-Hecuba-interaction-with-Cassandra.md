# Hecuba interaction with Cassandra

## Cache
Hecuba can be configured to use a cache for every `StorageObj`. In this way, the objects inserted and retrieved more often will be held in memory for fast access.

The size should be defined as an environment variable by doing `export MAX_CACHE_SIZE = 100`, where the size is defined as the number of objects <key, value>. In the same way, setting `MAX_CACHE_SIZE` to 0 deactivates the cache.

The underlying mechanism to write the data to Cassandra can be configured with a couple of variables:
* `WRITE_BUFFER_SIZE`: Maximum number of objects <key, value> held in memory pending to be written.
* `WRITE_CALLBACKS_NUMBER`: Maximum number of callbacks chains managed by Hecuba when writing to Cassandra. Useful to distribute the work among different I/O threads.
* `WRITE_IO_THREADS`: Maximum number of threads used by the client driver to send the data to Cassandra. 
* `WRITE_LOW_WATERMARK`: Low watermark for pending requests in the driver's memory.
* `WRITE_HIGH_WATERMARK`: High watermark for pending requests in the driver's memory. 

When the writing buffer holds `WRITE_BUFFER_SIZE` elements, the inserts become blocking operations.


### Coherence with Cassandra
To avoid replacing data which has not been written in Cassandra **the cache doesn't replace the objects which are not persistent**. This can lead to the cache holding only data that is pending to be written and replacing data which is used repeatedly. To avoid this situation it is recommended to set the `MAX_CACHE_SIZE` to a higher number than the `WRITE_BUFFER_SIZE`.

### Operations implemented
If the data does not conform with the Cassandra structure an exception is thrown and `PyExc_TypeError` is raised.

- Get(keys): Returns the required data whether is stored in memory or in Cassandra. If it doesn't exist and empty vector is returned, and later a `PyExc_KeyError` is raised.
- Put(keys,values): Delegates the data to its internal writer to be inserted into Cassandra asynchronously. If the cache size is larger than 0, a copy of its data is held in memory. 
- Delete(keys): Removes the referred data synchronously from Cassandra and later removes the in memory copy if present. If it doesn't exist an exception is thrown and `PyExc_KeyError` raised.

## Prefetch
The prefetch is the mechanism for which we can read a set of data efficiently.
The number of elements in memory waiting to be read is defined by `PREFETCH_SIZE`. This mechanism is used by the `StorageObjs` iterators which pull the data from Cassandra using ranges of tokens set by Hecuba.

### Operations implemented

- Get_next(): Returns the next row of data belonging to the token ranges. When no more data is present a `nullptr` value is returned and `PyExc_StopIteration` raised.

## Particular case: Arrays

The need (#64) to store numpy's ndarrays in a smart way to distribute its data along the different nodes and to allow operations to be performed on different subsets of the ndarrays has driven the development of the following mechanism.

The main idea is to partition the data into subsets using Space Filling Curves techniques.

### Concepts
Block_size: May be defined by the user. If not defined a 4KBytes size is used.

Clustering size: Number of blocks belonging to the same cluster are stored in the same node. Can be defined by the user as an environment variable `export ARRAY_CLUSTER_SIZE = 4`. The value is then approximated to a power of 2.

Space filling curve: Algorithms to compute the Ids of the arrays subsets.

Array metadata: Comprised of the shape, which is the number of elements in each dimension, the data type of the inner data, the size in bytes of a single element and the algorithm used to partition.

### Operations workflow

Hecuba automatically transforms the numpy's ndarrays to `StorageNumpy` to bring these functionalities without the user knowledge. In this way, the object behaves as an `ndarray` but we can handle its data transparently and configure the storage according to our needs.

#### Write

The `StorageNumpy` provides methods to make persistent the `ndarray` and to retrieve its data, as well as cleaning up upon deletion or replacement.

When the Hfetch module receives a Numpy array the partitioning and storage of the data is delegated to the `NumpyStorage`. This submodule divides the array using the block_size, cluster_size and the algorithm designated by the user.

The first step is to extract the metadata from the array. Subsequently, the partitioning and storage of the subsets starts. A mechanism for which the partition algorithm produce partitions one by one, allows overlapping the asynchronous writes with the computation of the next partition.

Ultimately, the metadata is returned to the Hfetch module, serialized and stored as if it was the numpy.


#### Read

When a StorageObj makes use of a ndarray, it creates a StorageNumpy which loads the `ndarray`. The StorageNumpy uses its `uuid::storage_id` to identify the array needed and requests the array to the hfetch module.

Internally, Hfetch loads the metadata from Cassandra identified by the storage_id. The metadata is used to compute the different cluster and block ids of each subset and perform get operations on the internal cache.
When all the subsets are in memory, they are merged again using the same algorithm which originally divided them.

The last step consist of the creation of the ndarray from the data, without making any copy, and returning it to the `StorageNumpy` which will make the object its base class.


### Partitioning algorithms


#### No partitions
The array is stored entirely in a single row, without partitioning, which works good for small arrays. However, Cassandra usually have a limit of 16-32KB where larger writes produce errors.

#### Z-order curve
The array is divided into blocks with exactly the same number of elements in each dimension unless they are bounds. In this case, the remaining elements will conform the block.

Once a block is generated, the cluster_id and block_id are set. They are generated by calculating the Zorder value, which is generated alternating the bits of the block coordinates. Then, the upper part of the result defines the cluster_id, and the lower bits the block_id. In this way, closer blocks will get under the same cluster or will have consecutive cluster_id.

### Side effects
- The cache stores the numpy metadata only.
- The prefetch currently returns their StorageId instead of the numpy data. #116

