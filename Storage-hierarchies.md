Data can be found / replicated in the following levels:

1) Python Object memory

2) Hecuba C++ Internal Cache

3) Hecuba C++ Internal write queue

4) Storage

It can take some time since an object or attribute is marked for deletion until it reaches the Storage. Therefore, we can't guarantee reading while writing o deleting will obtain the most up-to-date information.

# Make / Delete / Stop persistent

`make_persistent` will write all the data from memory to persistent storage. `StorageDict` will free the in-memory data while `StorageObj` and `StorageNumpy` may decide to keep a copy.

`stop_persistent` will stop sending data to level 2) or lower. Data will be kept in the object's memory. Requesting data which was persisted will not succeed unless it was already cached in level 1).

`delete_persistent` will stop writing to storage, delete the which we know is not shared with other objects, and then delete the in-memory data (TBD https://github.com/bsc-dd/hecuba/issues/148).
