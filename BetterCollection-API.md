# Rationale
The Java Collections API is an essential part of any Java developer's toolkit.  The standard implementations are simple, reliable, performant, and have enough features to satisfy what most software components need from them.
But there are a few features that the Collections API lacks which can prove useful and even essential in certain situations.  The lack of these features at times requires developers to write complex, otherwise-unnecessary book-keeping code to ensure the integrity of the data structures backed by the standard collections.
The BetterCollection API is an extension of the Java Collections API with a few added features which can, on occasion, save developers a great deal of trouble and reduce unnecessary code.

# Added Capabilities
## Transactionality
The BetterCollection API exposes the notion of transactions.  It allows callers to obtain various kinds of locks on a collection in which compatible operations may be done safely.  It also provides change detection, where a caller can determine if a collection has been modified since last inspection.
## Modification Allowability Checking
The Collections API provides mechanisms for determining if some of the modification methods on a Collection had an effect, but in order to determine the allowability of a particular modification, that modification must be attempted.  In addition, there is no mechanism to expose the reason a modification is disallowed.  The method only has the options of returning false or throwing an exception.
The BetterCollection API exposes methods to query whether any singular modification is possible and provides a reason code which is easy for devs to reason on either in code or during debugging.
## Element Materialization
The Java Collection is essentially a bag of values.  Sometimes that bag is ordered.  In the case of a List, the bag is accessible by index.  But the Collections API has no notion of an element in a collection.
Often it is desirable to track and perform operations on a specific element in a collection.  For example:
* A child node in a tree may be interested in whether it is still contained in its parent's children list.  It may also be interested in its position in that list.
* A method that adds an event listener might wish to return an interface capable of removing that listener from the list quickly.
* An action on a UI list item might alter its value in the model, or insert a new item adjacent to itself.
In such cases, each access and modification operation on the collection first needs to find the value in the collection, often multiple times.  If the collection is not distinct (a Set) or if the caller does not have access to an equivalent value for searching, this seek operation is typically linear time.
The BetterCollection API exposes the notion of elements.  If a caller possesses the ElementId (like an address) of an element in a BetterCollection, access to that element's value is typically constant time.  For BetterList, the BetterCollection API's List extension, determining the index of an element is faster than linear time.  BetterCollection also exposes the ability to perform certain types of modifications using elements:
* The value of an element can be modified (typically constant time)
* An element can be removed (faster than linear time, faster than removal by value even for BetterSets and often faster than by index for BetterLists).
* An element can be added adjacent to a given element
* An element can be added the the collection within a range of elements