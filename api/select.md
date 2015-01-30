# select
NOTE: Each of these queries presented here may be incomplete and may be lacking the final rendering call: [to_string](https://github.com/EyeballNetworks/casst/wiki/to_string).

The casst select API begins with a few different entrypoints.

```cpp
casst::select           // SELECT
casst::select_distinct  // SELECT DISTINCT
casst::select_count     // SELECT COUNT (*)
```

Each of these functions takes an arbitrary number of lvalues representing the columns to select. A valid option for this is also `casst::all()` which will render as `*` in the select. From there, the only choice is to continue with the `from` member function, which takes the keyspace.table name as a string.

```cpp
casst::select("foo", "bar").from("kitty")
// SELECT foo, bar FROM kitty
```

After this, you have the choice of a few functions and the order you choose is up to you. The supported members are enumerated below.

### where
This accepts a variadic number of arguments which are conditions for filtering results. Generally, you'll AND them together using either form of [`casst::and_`](https://github.com/EyeballNetworks/casst/wiki/and).
```cpp
casst::select("foo", "bar").from("kitty").
  where(casst::equal("spam", "eggs"))
// SELECT foo, bar FROM kitty WHERE spam = 'eggs'
```

### order_by
This is a function template parameterized on the ordering type which takes the lvalue column name. The default ordering is `casst::order_by::asc`.
```cpp
casst::select(casst::all()).from("playlists").
  where(casst::equal("id", "fancy-id")).
  order_by<casst::order_by::desc>("song_order")

// SELECT * FROM playlists WHERE id = 'fancy-id'
// ORDER BY song_order DESC
```

### limit
```cpp
casst::select(casst::all()).from("playlists").
  where(casst::equal("id", "fancy-id")).
  limit(10)

// SELECT * FROM playlists WHERE id = 'fancy-id'
// LIMIT 10
```

### allow_filtering
```cpp
casst::select(casst::all()).from("playlists").
  where(casst::equal("id", "fancy-id")).
  allow_filtering()

// SELECT * FROM playlists WHERE id = 'fancy-id'
// ALLOW FILTERING
```
