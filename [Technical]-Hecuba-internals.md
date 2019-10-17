# Objects Naming

Users give a `name` to reference a persistent object. This name is used to build a `storage_id[UUID]` to reference the object internally in Hecuba. However, we also use the name to organize the results in persistent storage. 

We aim to separate how users reference the data (user model) from how we organize the data (data model).

## Cassandra - ScyllaDB specific

When storing data with Cassandra and ScyllaDB the following conventions are used:

A valid `name` (id) it can have two forms:
1) `outer_name.internal_name`
2) `internal_name`

In case 2) we will add the prefix `my_app.` to the name.

The `outer_name` will be the keyspace and the `internal_name` the table. 

Exception: `StorageObj`. In this case, the table will be the class name in lowercase. The name will remain untouched.

### Nested objects

For now, nested objects take the same `keyspace` as the parent, and the table will be based on the parents table + `_` + the object name (e.g. the class name for a `StorageObj`). 


# Storage hierarchies

Data can be found / replicated in the following levels:

1) Python Object memory

2) Hecuba C++ Internal Cache

3) Hecuba C++ Internal write queue

4) Storage

It can take some time since an object or attribute is marked for deletion until it reaches the Storage. Therefore, we can't guarantee reading while writing o deleting will obtain the most up-to-date information.

## Make / Delete / Stop persistent

`make_persistent` will write all the data from memory to persistent storage. `StorageDict` will free the in-memory data while `StorageObj` and `StorageNumpy` may decide to keep a copy.

`stop_persistent` will stop sending data to level 2) or lower. Data will be kept in the object's memory. Requesting data which was persisted will not succeed unless it was already cached in level 1).

`delete_persistent` will stop writing to storage, delete the which we know is not shared with other objects, and then delete the in-memory data (TBD https://github.com/bsc-dd/hecuba/issues/148).
