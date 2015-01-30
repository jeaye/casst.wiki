# create::table
NOTE: Each of these queries presented here may be incomplete and may be lacking the final rendering call: [to_string](https://github.com/EyeballNetworks/casst/wiki/to_string).

The casst create::table API begins with two entrypoints.

```cpp
casst::create::table  // CREATE TABLE
casst::create::table_if_not_exists  // CREATE TABLE IF NOT EXISTS
```

From there, whe need to specify our columns and our primary key.

### columns and primary_key
columns is a varidiac function taking in each lvalue column name and type. The primary_key function is also variadic and uses a specialized `casst::create::composite` wrapper for composite keys.
```cpp
casst::create::table("table").
  columns(casst::text("name")).
  primary_key("name")

// CREATE TABLE table ( name text, PRIMARY KEY ( name ) )
```

### composite keys
```cpp
casst::create::table("table").
  columns(casst::text("name")).
  primary_key(casst::create::composite("name", "age"), "location")

// CREATE TABLE table ( name text, PRIMARY KEY ( ( name, age ), location ) )
```
