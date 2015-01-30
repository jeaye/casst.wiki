# logical AND
In many different cases, you'll have the need to group a number of assignment or comparisons together using a logical AND. casst supports this in two forms: nullary, and variadic.

## examples
### nullary
```cpp
casst::select("foo", "bar").from("kitty").
  where
  (
    casst::equal("spam", "eggs"),
    casst::and_(), // nullary AND is used in-place
    casst::equal("kind", "jazz")
  )

// SELECT foo, bar FROM kitty
// WHERE spam = 'eggs' AND kind = 'jazz'
```
### variadic
```cpp
casst::select("foo", "bar").from("kitty").
  where
  (
    casst::and_ // places an AND between each of its params
    (
      casst::equal("spam", "eggs"),
      casst::equal("kind", "jazz"),
      casst::greater("age", 18),
      casst::not_equal("alive", true)
    )
  )

// SELECT foo, bar FROM kitty
// WHERE spam = 'eggs' AND kind = 'jazz'
// AND age > 18 AND alive <> true
```
