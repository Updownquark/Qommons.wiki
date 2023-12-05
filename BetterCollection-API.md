# Rationale
The Java Collections API is an essential part of any Java developer's toolkit.  The standard implementations are simple, reliable, performant, and have enough features to satisfy what most software components need from them.

But there are a few features that the Collections API lacks which can prove useful and even essential in certain situations.  The lack of these features at times requires developers to write complex, otherwise-unnecessary book-keeping code to ensure the integrity of the data structures backed by the standard collections.

The BetterCollection API is an extension of the Java Collections API with a few added features which can, on occasion, save developers a great deal of trouble and reduce unnecessary code.

# Added Capabilities
## Transactionality
The BetterCollection API exposes the notion of transactions.  It allows callers to obtain read or write locks on a collection in which compatible operations may be done safely.  Although not implemented in Qommons, this feature facilitates batching of changes in [ObservableCollection](https://github.com/Updownquark/ObServe/wiki/ObservableCollection-API).  See [Causable](https://github.com/Updownquark/Qommons/wiki/Causable) for more information on this mechanism.

This transactionality may or may not be backed by real thread-safe locks.

## Change detection
The BetterCollection API provides change detection via the [Stamped](https://github.com/Updownquark/Qommons/wiki/Stamped) API, where a caller can determine if a collection has been modified since last inspection.

## Modification Allowability Checking
Java's Collections API provides mechanisms for determining whether some of its modification methods had an effect, but in order to determine the allowability of a particular modification, that modification must be attempted.  In addition, there is no mechanism to expose the reason a modification is disallowed.  The method only has the options of returning false or throwing an exception.

The BetterCollection API exposes methods to query whether any singular modification is possible and provides a reason code which is easy for devs to reason on either in code or during debugging.

## Element Materialization
The Java Collection is essentially a bag of values.  Sometimes that bag is ordered.  In the case of a List, values in the bag is accessible by index.  In Sets values can be more efficiently retrieved by value.

But often it is desirable to track and perform operations on a specific element in a collection.  For example:
* A child node in a tree may be interested in whether it is still contained in its parent's children list.  It may also be interested in its position in that list.
* A method that adds an event listener might wish to return an interface capable of removing that listener from the list quickly.
* An action on a UI list item might alter its value in the model, or insert a new item adjacent to itself.

In such cases, each access and modification operation on the collection first needs to find the value in the collection, sometimes multiple times.  If the collection is not distinct (a Set) or if the caller does not have access to an equivalent value for searching, this seek operation is typically linear time.

The BetterCollection API exposes the notion of elements.  If a caller possesses the ElementId (like an address) of an element in a BetterCollection, access to that element's value is typically constant time, regardless of the structure of the collection.  BetterCollection also exposes the ability to perform certain types of modifications using elements:
* The value of an element can be modified (typically constant time)
* An element can be removed (faster than linear time, faster than removal by value even for [BetterSet](https://github.com/Updownquark/Qommons/wiki/BetterCollection-API#betterSet)s and often faster than by index for BetterLists).
* An element can be added adjacent to a given element
* An element can be added the the collection within a range of elements

This fine-grained control and performance enhancement can be very useful in certain situations.

# Characteristics

BetterCollections are always ordered.  Iteration follows a determinate order and methods for access to adjacent elements are defined.  BetterCollections do **not** have to be index-accessible, they do **not** need to have pre-determined order for a given modification pattern.  They only need to have a constant element order as part of their state at any given time.

BetterCollection extends Deque.  Almost no collection exists whose structure prevents it from effectively implementing a double-ended queue.  Though not all standard collections implement Deque, all of them (except HashSet, but including LinkedHashSet) could do so with no alteration to their structure.  Deque-compatible structure naturally follows from the ordered constraint of BetterCollection detailed above.

Most standard Java collection implementations have internal structure that satisfies all the BetterCollection constraints and have parallel BetterCollection implementations.

# Features
The BetterCollection interface, as well as its [extensions](https://github.com/Updownquark/Qommons/wiki/BetterCollection-API#extensions), implements a great deal of the Collections API functionality in default methods which use the element-accessible nature of BetterCollection to achieve maximum performance.  This makes implementing these methods in each implementation unnecessary, so implementing BetterCollection or one of its extensions involves much less boilerplate than it would otherwise.

An element in a BetterCollection is represented by the CollectionElement class.  This class exposes
* a get() method to get the current value of the element
* a getElementId() method to get the ID (like the address) of the element

ElementId exposes:
* isPresent(), whether the element is still present in the collection.  Once an element is removed, that element can never be re-added.
* compareTo(ElementId), which compares two elements by order in the collection.  This will throw an exception if the two elements are not from the same collection.

As part of its element-centric API BetterCollection exposes:
* getTerminalElement(boolean) gets the element at the beginning or end of the collection
* getAdjacentElement(ElementId, boolean) gets the next or previous element in the collection
* getElement(ElementId) gets an element by its ID
* getElement(E, boolean) searches for an element whose value is equivalent to the given one, starting either from the beginning or the end
* mutableElement(ElementId).  Returns a MutableCollectionElement, which is a CollectionElement that also exposes:
    * set(E) to change the value of the element
    * remove() to remove the element
    * Methods to determine the possibility of the above operations, discussed below

BetterCollection also provides:
 * A `reverse()` method which produces a BetterCollection that is a pass-through to `this`, but with all the elements in reverse order.  The reverse() method is defaulted and the collection returned by default has the same performance characteristics as the source with only the tiniest bit of constant-time extra overhead.
 * A move() method that moves an element within the collection.  In addition to possible efficiency improvements this method is useful over the typical remove-then-add paradigm because it is sometimes possible to move elements in collections which cannot be added to.
 * The `boolean containsAny(Collection<?> collection)` method.

## Change Allowability Detection
In Java's collection API, some methods return a boolean indicating whether an action succeeded, e.g. whether the provided value was actually added to the collection.  BetterCollection exposes methods to determine whether any particular operation would succeed, without actually attempting it.  In addition, it provides some information on the nature of the constraint preventing an operation. 
 These methods include:
 * BetterCollection.canAdd().  This method accepts a value to be added and the (nullable) IDs of elements that the value should be added after and/or before.  The result is null if the addition is possible anywhere in the specified range.  A non-null value describes the reason why the operation is prohibited or impossible.
 * BetterCollection.canMove().  This method accepts most of the same parameters as move() to determine the possibility of a given move operation.
 * MutableCollectionElement.isEnabled().  This method describes whether the set operation is available in general for a collection element.  It accepts no value, and returns a non-null rationale only if set is unavailable for that element for any potential value.
 * MutableCollectionElement.isAcceptable().  Describes whether the set operation is available on the element for a particular value.
 * MutableCollectionElement.canRemove().  Describes whether an element can be removed from the collection.

# Extensions
## BetterList
A BetterList is a BetterCollection that also implements the Collections API's List interface.  However, the contract for BetterList differs slightly from List's:
* The Collection API's List states that any List must allow insertion of values at arbitrary positions in the list.  Essentially, that a List's order is completely controlled by the user.  BetterList does **not** require this.  BetterList exposes the isContentControlled() method.  The boolean from this method will be true if the BetterList instance obeys the Java List API as described here, allowing additions at arbitrary locations in the list.  A false value indicates that some modifications will not be enabled.
* A BetterList is defined as a BetterCollection whose elements and operations are index-accessible in faster than linear time.  The List interface's documentation specifically states that index access and operations may be linear time.

The motivation for these differences is that List is the only Collections API interface containing index-operation methods.  In the case of a collection like a LinkedList where index-operations are all linear time, there is very little benefit to implementing these operations in the collection itself, as they could be implemented externally by iteration with no performance detriment and very little additional code complexity.

Conversely, there are standard collections that could expose faster-than-linear index operations, but do not, because they do not follow the arbitrary-position contract of List.  TreeSet is an example of this, where index operations could all be logarithmic time; but users who wish to access elements by index are forced to iterate.

### Features
BetterList, as a List extension, exposes access to its values and value modification by index.  Access is always better than linear and modification typically is as well.  Additionally, BetterList provides methods to link the index-accessible nature of List and the element-accessible nature of BetterCollection.
* Access to an element by index
* Determination of an element's index (and the reverse, the number of elements between the given element and the end of the list)

BetterList provides high-performance default implementation of the `listIterator(int)` and `subList(int, int)` methods.

## BetterSet
A BetterSet is a BetterCollection whose elements are unique.

The additional contract specifications of BetterSet are essentially identical to those of Set.  A BetterSet contains no 2 equivalent values.  The Set interface specifies that the definition of an equivalent value is via the `Object.equals(Object)` method.  Though BetterSet does not explicitly change this, it is worth noting that multiple standard collections do not actually use this definition:
* SortedSets typically use comparison value==0 to define equivalence.  Though the contract states that elements with comparison==0 should also be equals according to Object.equals, this is not enforced and Object.equals is never called.
* Though there is no standard IdentityHashSet class, the key set of an IdentityHashMap uses identity equivalence (o1==o2) and intentionally violates the Set contract.

Rather than defining set equivalence according to a particular universal method and then violating it where convenient, the BetterCollection API treats equivalence as essentially an implementation detail.  However equivalence is defined in a particular BetterCollection, all methods that search in or operate on the collection by value should follow it consistently.  And if that collection happens to be a BetterSet, the set distinctness should also be consistent with it.

### Features
BetterSet is mostly a tagging interface specifying that its implementations obey additional constraints over and above the parent collection interface.  Unlike Set, however, BetterSet provides a few additional API methods:
 * getOrAdd().  This method is very similar to BetterCollection.addElement(), accepting the same arguments which are a value to add, after and before elements to constrain the addition range, and a boolean indicating a preference of which end of the range to add the value to.  But the BetterCollection method will return null if the addition is not possible, e.g. because the element already exists in the collection.  This method will always return an element if there is one after the method call, whether it was added as a result of the operation or not.  2 optional Runnables are accepted as well, which are invoked if the element was not present and must be added.  The first runnable is invoked before the value is added to the set, and the second after the addition.
 * isConsistent(ElementId).  Determines whether the collection's by-value storage structure is valid at the given element.
 * repair(ElementId, RepairListener<T>).  Repairs the collection's by-value storage structure if necessary by removing and re-adding elements as necessary.  The optional listener will be called for each removal and re-addition, allowing callers to keep track of how the collection is changed.
 * checkConsistency().  Like isConsistent(ElementId), but checks the by-value structure of the entire collection.
 * repair(RepairListener<T>).  Like repair(ElementId, RepairListener<T>), but repairs the entire collection.

BetterSet benefits uniquely from the element-accessible nature of BetterCollection.  In standard Sets, after a value has been stored by its unique characteristics, those characteristics are the only efficient way to retrieve the value.  If those characteristics are changed on that instance, it becomes inaccessible by the normal by-value methods like contains and remove.  The set becomes corrupt, and this one change can even affect the findability of other elements in the set.

For example, if there is a tree set of values sorted by name, and the name of one of the items changes, the tree may become invalid below that item's node in the tree, with one branch or the other becoming inaccessible.  The only 2 ways to mitigate this problem are to detect that the change is coming, remove the value, allow the change, then re-insert the value; or to iterate through the items in the set and remove via the iterator.

In a BetterCollection, a CollectionElement and its ID are always valid as long as they are present in the collection.  And an element's findability in the set is never affected by its content (value).  If a it is known that values in a set can change, the developer may store the set's elements in such a way that when a value is changed, the element can be used after the fact to access the value, perhaps determine whether the change affected its findability in the set, and remove the value if necessary.  All this with no iteration and no searching.

In addition to remaining valid in its by-element API, as documented above, the repair() methods can be used to repair a collection that has become invalid by such an external change.

## BetterSortedList
Java provides Set and SortedSet, which is a Set that is sorted; and it provides List, but does not provide a SortedList API, or a list that is sorted, but which may contain multiple equivalent (and therefore adjacent) values.  BetterSortedList is this for the BetterCollection API.

BetterSortedList provides much of the functionality of Java's NavigableSet, but without the added distinctnes constraint.

BetterSortedSet adds an indexFor(Comparable) method, which functions like `Collections.binarySearch(List<E> list, E value)` but performs better than that method would on a BetterSortedSet by taking advantage of the internal structure of the set rather than using repeated logarithmic index access.

BetterSortedList links the value-navigation capability of NavigableSet and the element-access capability of BetterCollection with the `CollectionElement<E> search(Comparable<E> search, SortedSearchFilter filter)` method.  This method finds and returns the element in the set whose value most closely matches the search and that obeys the filter.  `SortedSearchFilter` is an enum with values:
* `Less`, which instructs the search to return the last element less than or equal to the search (i.e. for which `search.compareTo(value)>=0`), or null if there is no such element.
* `PreferLess`, which instructs the search to return the last element less than or equal to the search if one exists, or the first element in the collection if there is no such element.
* `OnlyMatch`, which instructs the search to return the element that matches the search, or null if there is no such element.
* `PreferGreater`, which instructs the search to return the first element greater than or equal to the search (i.e. for which `search.compareTo(value)<=0`) if one exists, or the last element in the collection if there is no such element.
* `Greater`, which instructs the search to return the first element greater than or equal to the search, or null if there is no such element.

A cautionary note, the filtering on this method functions somewhat unintuitively.  The Comparable passed to the search is treated as a stand-in for a value passed to one of the by-value search methods, so it should return a positive value from compareTo(E) on a value in the Set if a hypothetical value matching the search is greater than the value being compared, and vice-versa.  But, e.g., the SortedSearchFilter.Less value will allow only results for which search.compareTo(value)**>=**0.  This makes sense if you think about it, as a value that the search is a stand-in for would be greater than the result, but it is sometimes difficult to reason on.

BetterSortedList overrides BetterList.subList(int, int) to return a BetterSortedList, identical to the sub list between the values in the set at the given indexes.

## BetterSortedSet
A BetterSortedSet is a BetterSet that extends NavigableSet (a SortedSet extension that provides a great deal more capability) as well as BetterSortedList.  The contract of NavigableSet is faithfully reproduced, with the exception of the set equivalence constraint mentioned in the BetterSet section above.

### Features
BetterSortedSet improves on the navigation capability of NavigableSet.  In order to navigate in a NavigableSet, the user must provide an actual value of the set's type, `E`, compatible with the set's comparison.  BetterSortedSet allows navigation via an arbitrary `Comparable<E>`, allowing a user to navigate the set based on the known behavior of the set's element comparison without requiring an actual value.

This comes in handy, for example, when searching through a set of entities sorted by name, where only the name of the entity being searched for is known.  Thanks to this enhanced functionality, there would be no need to synthesize a dummy entity instance in order to find the value by name.

The subSet functionality of SortedSet is also available by Comparable rather than purely by value.

BetterSortedSet implements BetterList, providing access and modification to elements by index.  Index operations on sorted sets are typically logarithmic.

BetterSortedSet provides default implementations of all additional SortedSet and NavigableSet methods, implemented using the search method (which is not defaulted).  This includes all the headSet, tailSet, and subSet methods, which typically require a large amount of code in a SortedSet implementation.

BetterSortedSet overrides BetterSortedList.subList(int, int) to return a BetterSortedSet, identical to the sub set between the values in the set at the given indexes.

# Implementations
Several BetterCollection implementations are provided.
* BetterTreeList.  The standard arbitrary-position BetterList implementation.  This list's internal structure uses a binary tree (so index operations are logarithmic), but no specific ordering or distinctness of the values is enforced.  All modifications are allowed.  This class also exposes its tree structure publicly.  This could, for example, allow a sorted but not distinct list to be maintained externally in logarithmic time.  (An array-based BetterList is not possible to efficiently implement.  This is because the content of an element in a BetterCollection should not be affected by the addition of elements earlier in the list.  this means that an array-based BetterList would need to maintain a lot of extra information to keep track of elements, negating its performance benefits.)
* BetterHashSet.  The BetterSet analogue to Java's LinkedHashSet.  Value search, removal, update, and addition to either end of the set are constant time.  Addition at arbitrary positions in the set is supported (via element methods--BetterList is not implemented), but requires linear time.  BetterHashSet creation has many options, so creation of BetterHashSet uses the builder pattern (`BetterHashSet.build()` to start).
* BetterSortedTreeList.  Works similarly to BetterTreeList, but enforces sorting on its elements.
* BetterTreeSet.  The BetterSortedSet analogue to Java's TreeSet.  Values are sorted into a red-black-type binary search tree.
