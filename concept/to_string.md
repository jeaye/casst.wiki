# string building
casst works in a fashion that makes it a string builder. A glorified string concatenator, one has said. Still, all casst produces for you is a string. For each member function call you make and each step you make in a query, casst is keeping track of all the type information and ultimately builds you a string for everything you described.

In each query, to get the rendered string, you must call the `to_string` member. **The query types themselves are not convertible to strings.** Some query types don't have `to_string` members because they don't represent complete queries (perhaps they're just composition wrappers).

For each query type, see the documentation here on the wiki. You might also consider looking at the [test cases](https://github.com/EyeballNetworks/casst/tree/master/test/include).
