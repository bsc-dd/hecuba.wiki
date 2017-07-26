# Hecuba interaction with cassandra

## Cache
Hecuba can be configured to use a cache for every `StorageObj`. In this way, the objects inserted and retrieved more often will be held in memory for fast access.

The size should be defined as an environment variable by doing `export MAX_CACHE_SIZE = 100`, where the size is defined as the number of objects <key, value>. In the same way, setting `MAX_CACHE_SIZE` to 0 deactivates the cache.

The underlying mechanism to write the data to Cassandra can be configured with a couple of variables:
* `WRITE_BUFFER_SIZE`: Maximum number of objects <key, value> held in memory pending to be written.
* `WRITE_CALLBACKS_NUMBER`: Maximum number of threads achieved when writing the data to Cassandra. 

When the writing buffer holds 'WRITE_BUFFER_SIZE' elements the inserts become blocking operations.


### Coherence with Cassandra
To avoid replacing data which has not been written in Cassandra **the cache doesn't replace the objects which are not persistent**. This can lead to the cache holding only data that is pending to be written and replacing data which is used repeatedly. To avoid this situation it is recommended to set the `MAX_CACHE_SIZE` to a higher number than the `WRITE_BUFFER_SIZE`.


## Prefetch

The prefetch is the mechanism for which we can read a set of data efficiently.
The number of elements in memory waiting to be read is defined by `PREFETCH_SIZE`.

