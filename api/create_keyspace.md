# create::keyspace
NOTE: Each of these queries presented here may be incomplete and may be lacking the final rendering call: [to_string](https://github.com/EyeballNetworks/casst/wiki/to_string).

The casst create::keyspace API begins with two entrypoints.

```cpp
casst::create::keyspace  // CREATE KEYSPACE
casst::create::keyspace_if_not_exists  // CREATE KEYSPACE IF NOT EXISTS
```

From there, whe need to specify our replication.

### with_replication_simple
The simple replication option takes a single replication factor.
```cpp
casst::create::keyspace("cmb_tables").
  with_replication_simple(casst::create::replication_factor(1))

// CREATE KEYSPACE cmb_tables WITH REPLICATION =
// { 'class': 'SimpleStrategy', 'replication_factor': 1 }
```

### with_replication_network_topology
The network toplogy replication option takes a variadic number of data denters, which it uses to build the final JSON-like string.
```cpp
casst::create::keyspace<casst::create::if_not_exists>("cmb_tables").
  with_replication_network_topology(casst::create::data_center("dc1", 1))

// CREATE KEYSPACE IF NOT EXISTS cmb_tables WITH REPLICATION =
// { 'class': 'NetworkTopologyStrategy', 'dc1': 1 }
```

After this, you can specify durable writes.

### and_durable_writes
```cpp
casst::create::keyspace("cmb_tables").
  with_replication<casst::create::simple_strategy>
  (
    casst::create::replication_factor(1)
  ).
  and_durable_writes(false)

// CREATE KEYSPACE cmb_tables WITH REPLICATION =
// { 'class': 'SimpleStrategy', 'replication_factor': 1 }
// AND DURABLE_WRITES = false
```
