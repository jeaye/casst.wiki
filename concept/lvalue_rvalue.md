# lvalues and rvalues in casst
Like in C++, there is a distinction in casst between lvalues and rvalues. lvalues are *typically* on the left side of an expression, while rvalues are *only* on the right side of an expression. In C++, an lvalue is any value bound to a name. In casst, it's quite similar. Let's look at an example.

## In C++
```cpp
std::string a{};
a = "foo"; // a: lvalue; "foo": rvalue
```
## In casst
```cpp
casst::equal("a", "foo") // yields: a = 'foo'
```

In the above example, casst knows that `"foo"` is an rvalue because it's on the right hand side of an `=`. With that said, lvalues _can_ be on the right hand side. In this case, you let casst know by wrapping the string literal in something the binds to an lvalue. Like in C++, lvalue binding is stronger than rvalue.

## In C++
```cpp
std::set<std::string> s;

// s (lvalue) = s (lvalue) + { ... } (rvalue)
s = s + { "foo", "bar" }; // assuming a valid op+ overload

// s (lvalue) = { ... } (rvalue) + s (lvalue)
s = { "foo", "bar" } + s;
```
## In casst
```cpp
// Following the first analogous C++ example, sum can determine the
// left side is an lvalue and it assumes the right side is an rvalue.
casst::equal("s", casst::sum("s", casst::json::set{ "foo", "bar" }))

// yields: s = s + { 'foo', 'bar' }

// When s, an lvalue, is on the right, you need to explicitly tell
// casst that it's an lvalue. If you don't, casst will treat s as an
// rvalue, making it a quoted string literal.
casst::equal
(
  "s",
  casst::sum(casst::json::set{ "foo", "bar" }, casst::column("s"))
)

// yields: s = { 'foo', 'bar' } + s
```

## `casst::column`
As shown above, `casst::column` is one way to mark a string or value as an lvalue. It's called `casst::column` and not, say, `casst::lvalue` because it should be used as though you're saying *"Please treat this name as though it's the name of a column, not a string."*.

## Final example
As one last example, we'll consider row splices. Row splices are tuple-like sets which can either contain lvalues or rvalues. Without this sort of contextual deduction, casst would have a hard to knowing when to quote strings as rvalues.

## In casst
```cpp
casst::row_slice
(
  casst::column("foo"),
  casst::column("bar")
)
// yields lvalues: ( foo, bar )

casst::row_slice
(
  "foo",
  "bar"
)
// yields rvalues: ( 'foo', 'bar' )
```

So, to compare two row slices, one full of lvalues, the other full of rvalues, you need to fill the lvalue row slice with columns. Otherwise, the row slice will assume all items are rvalues.

## In casst
```cpp
casst::equal
(
  casst::row_slice(casst::column("foo"), casst::column("bar")),
  casst::row_slice("spam", "jazz")
)

// yields: ( foo, bar ) = ( 'spam', 'jazz' )
```
