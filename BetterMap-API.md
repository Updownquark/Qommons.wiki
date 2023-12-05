The BetterMap API is an extension of the [[BetterCollection API|BetterCollection-API]] for maps.

A BetterMap is a java.util.Map whose entries are accessible similarly to collection elements in a BetterCollection.  Like the BetterCollection API, the BetterMap API enables faster access and modification and simplifies some data structures.

# Characteristics
Each key-value pair in a BetterMap is backed by a `MapEntryHandle`, which is a CollectionElement extension with a key.

A BetterMap's key set and entry set are instances of [[BetterSet|BetterCollection-API#betterset]].  The element IDs for these collections are identical to those of the corresponding MapEntryHandle in the map.  This allows element IDs gained using BetterSet methods to be used to get the handle on the corresponding map entry.

Like BetterCollection, BetterMaps are transactable and reversible.

# Extensions
## BetterSortedMap
A BetterSortedMap is a BetterMap whose keys are sorted and navigable.  BetterSortedMap extends NavigableMap.  Its key set and entry set are both instances of BetterSortedSet.  BetterSortedMaps are searchable by entry similarly to how BetterSortedSets are searchable by value.  The headMap, tailMap, and subMap methods of BetterSortedMap return BetterSortedMap instances.

# BetterMultiMap
The BetterMap API also includes multi-maps, or maps for which multiple values may be mapped to each key.  These function very similarly to single-value maps and their API is nearly identical, except that methods that return values return BetterCollections instead of single values.