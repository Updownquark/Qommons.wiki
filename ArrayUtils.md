# An overview of the utilities in `org.qommons.ArrayUtils`

The ArrayUtils class contains several utility methods useful for manipulating arrays. These included methods to:
* Add an element or several elements to an array
* Remove an element or all instances of an element from an array
* Concatenate several arrays into a single array
* Merge multiple arrays:
  * including only elements common to all arrays
  * excluding duplicates present in more than one array
* Search an array for an element
* Binary Search.  Binary search among elements in an array.  A generalized binarySearch(int min, int max, IntComparable) function is also provided that does not need any information about what is being searched.
* optimize(int min, int max, IntToDoubleFunction) uses binary search to find the "best" integer value in a range by some measure
* ~~Sort an array interactively--performing custom operations each time the given list is reordered. This can be used to sort multiple synchronized lists with a single operation.~~  **ArrayUtils.adjust is deprecated.**  Use [Collection Adjustment](https://github.com/Updownquark/Qommons/wiki/Collection-Adjustment) instead.
