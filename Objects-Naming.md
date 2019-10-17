Users give a `name` to reference a persistent object. This name is used to build a `storage_id[UUID]` to reference the object internally in Hecuba. However, we also use the name to organize the results in persistent storage. 

We aim to separate how users reference the data (user model) from how we organize the data (data model).

# Cassandra - ScyllaDB specific

When storing data with Cassandra and ScyllaDB the following conventions are used:

A valid `name` (id) it can have two forms:
1) `outer_name.internal_name`
2) `internal_name`

In case 2) we will add the prefix `my_app.` to the name.

The `outer_name` will be the keyspace and the `internal_name` the table. 

Exception: `StorageObj`. In this case, the table will be the class name in lowercase. The name will remain untouched.

## Nested objects

For now, nested objects take the same `keyspace` as the parent, and the table will be based on the parents table + `_` + the object name (e.g. the class name for a `StorageObj`). 