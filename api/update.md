# update
NOTE: Each of these queries presented here may be incomplete and may be lacking the final rendering call: [to_string](https://github.com/EyeballNetworks/casst/wiki/to_string).

The casst update API begins with only one entrypoint.

```cpp
casst::update  // UPDATE 
```

The entrypoint function expects a single table name. From there, you have two options.

### using
The variadic using function expects one or more `casst::option` items, which are either `ttl` or `timestamp` and must be combined with a [`casst::and_`](https://github.com/EyeballNetworks/casst/wiki/and).
```cpp
casst::update("foo").using_(casst::option::ttl(0))

// UPDATE foo USING TTL 0
```

### set
The variadic set function expects a list of assignments using `casst::equal` which are **not** combined with `casst::and_`, since they'll instead be comma-separated.
```cpp
casst::update("foo").using_(casst::option::ttl(0)).
  set
  (
    casst::equal("foo", casst::sum("foo", 2)),
    casst::equal("bar", "spam")
  )

// UPDATE foo USING TTL 0 SET foo = foo + 2, bar = 'spam'
```

After this, you have the between two more functions, `if_` and `where`, which are both variadic and must have their items be separated using `casst::and_`.

### where
```cpp
casst::update("foo").
  set(casst::equal("alive", true)).
  where(casst::equal("alive", false))

// UPDATE foo SET alive = true WHERE alive = false
```

### if_
```cpp
casst::update("foo").
  set(casst::equal("alive", true)).
  if_(casst::equal("alive", false))

// UPDATE foo SET alive = true IF alive = false
```
