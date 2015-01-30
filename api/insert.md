# insert
NOTE: Each of these queries presented here may be incomplete and may be lacking the final rendering call: [to_string](https://github.com/EyeballNetworks/casst/wiki/to_string).

The casst insert API begins with only one entrypoint.

```cpp
casst::insert  // INSERT INTO
```

The entrypoint function expects a single table name and a list of lvalue columns using `casst::columns`. From there, you must call `values`.

### values
The variadic values function maps a list of rvalues to the previously provided list of lvalue columns.
```cpp
casst::insert("users", casst::columns("id", "todo")).
  values(42, "meet the president")

// INSERT INTO users ( id, todo ) VALUES ( 42, 'meet the president' )
```

After this, you'll be able to specify a couple of options.

### using
Very similar to [update's using](https://github.com/EyeballNetworks/casst/wiki/update#using), this expects a variadic number of options that must be separated using `casst::and_`.
```cpp
casst::insert("users", casst::columns("alive")).
  values(true).
  using_
  (
    casst::option::ttl(42),
    casst::and_(),
    casst::option::timestamp(777)
  ).

// INSERT INTO users ( alive ) VALUES ( true )
// USING TTL 42 AND TIMESTAMP 777
```

### if_not_exists
```cpp
casst::insert("users", casst::columns("id", "todo")).
  values(42, "meet the president").
  if_not_exists()

// INSERT INTO users ( id, todo ) VALUES ( 42, 'meet the president' )
// IF NOT EXISTS
```
