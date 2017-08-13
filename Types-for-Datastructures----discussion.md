# Some notes on a possible type hierarchy for data structures

Thinking about this, I kept running into questions about what distinctions were useful to capture in the type system. Rather than try and answer these questions as I worked, this version errs on the side of making all such distinctions and we can decide later which Categories might be better merged. I have also not worried at all about getting the best possible names.

My main concern is Categories -- which are defined by the Operations usable on their members and the semantic restrictions on those Operations. All of these objects probably lie in some `DatastructuresFamily` so they cannot be `Collections` or `Mappings`. They may be used in the implementation of Collections and Mappings, but must be wrapped.

All the objects we are interested in are normally Mutable and support `ShallowCopy`. They can be made Immutable, at which point many Operations will give errors.

One important Category is actually isomorphic to the existing Iterators although we might want to have a set of synonyms for both the Category and the Operations. For now I'll call it `IsProducer`. Objects in `IsProducer` have two Operations (at least). For the existing Iterators they are `IsDoneIterator` and `NextIterator`, more generally we might call them `IsEmpty` and `Remove` (this is the one-argument version `Remove( <producer> )`). In a single-threaded context, if `IsEmpty` returns false, the next call to `Remove` should return an Object.

**Aside** -- underflow handling. There are three options for Removing from an empty `IsProducer` object -- an  Error, returning `fail`, or always wrapping the returned object as a plain list, so that `fail` can be distinguished from a Producer producing the object fail.  For Iterators this is expressly undefined in the documentation. I'd speak for returning `fail`. If you want to distinguish the object fail being returned from underflow, call `IsEmpty` first. This doesn't work in multi-threaded context -- but even then I'd suggest simply forbidding `fail` as something to have a Producer produce.

A Producer should be usable in a `for` loop. It is probably useful to allow a `Peek` Operation for all Producers that returns the next element that `Remove` would return, but does not remove it -- so any number of `Peeks` followed by a `Remove` should all return Identical (or at least equal) results.

The next Category is the dual of that -- a `Consumer`. This has just one operation `Add` (the two argument version `Add(<consumer>, <object>)`). If you're implementing a method that needs to be given somewhere to send a stream of objects, it wants to be passed a `Consumer`. 

An object which is both a `Producer` and a `Consumer` and satisfies the additional axiom that if it starts empty and finished empty after any sequence of `Add`, `Peek` and `Remove` operations then for each object `Added`, an equal Object has been returned by a subsequent `Remove` (and dually) could be called a `GeneralisedContainer`.  There are two strengthenings of this axiom that seem useful. 

* Set semantics -- so adding an Object equal to one already `Added` and not yet `Removed` is a no-op. Maybe call this a `SetContainer`. 

* Multiset semantics -- each object will be `Removed` exactly as many times as it was `Added`. In this case it makes sense to insist that objects returned by `Remove` are identical to those `Added`. This, I contend is a `Container`. Any `Stack` (including a GAP Plain List), Queue, Deque or DLL (if you make a choice of which end(s) to `Add` and `Remove` by default) or Priority Queue is a Container.

`IsStack`, `IsQueue` and `IsPriorityQueue` are now defined from `IsContainer` by axioms about which element is returned by `Remove`. Deques have a couple of additional operations and appropriate axioms. All Deques are Queues.

Once you are in either `IsSetContainer` or `IsContainer` it makes sense to define `Size`, although it may not be very meaningful in multi-threaded context.  There are some imaginable implementations where it would be slow to compute, but I think it's still reasonable to have it.

Another Category (containing for example HashSets that may not support deletion) lies in `Consumer`, but not necessarily `Producer`.   These Objects support at least `Add`, `\in,` `Size` and `Iterator` and have either set or multiset semantics. In the latter case, there should probably be a `Multiplicity` operation (and axiom `a in x = (Multiplicity(x,a) > 0)`). Binary Search trees (including balanced varieties), HashSets and plain lists sorted or otherwise all fit this Category. Call  these `GeneralisedSets` and `GeneralisedMultiSets` for now (GS and GMS for short). For datastructures of finite size we can always make an `Enumerator` from the `Iterator` by brute force, and there are cases when we can do much better, so we may as well assume that such objects have `Enumerator`.

Subcategories of GS and GSM might describe objects that support Operations like `IteratorSorted` and `IteratorInOrderOfAddition` (which make sense of BinarySearchTrees and some HashSet implemnentations respectively). There can then be corresponding `Enumerators`. The natural Operation for deletion seems to be two-argument version of `Remove` (`Remove( <datastructure>, <obj> )`), perhaps for `GeneralizedMultiSets` we might want `Remove( <gms>, <obj>, <instances> )`.  We have to define what these return. Perhaps the number of copies removed is the most useful. 
 
We also have to define the interaction of Iterators with mutation of these datastructures. Perhaps the best solution is the Java one of making any mutation invalidate all Iterators (and Enumerators). This is easily done by keeping a version number in the datstructure and in the Iterator. Checking that they match at each access is a small cost.

Objects like DLLs need a suitable way to traverse them and add or remove entries in any position. This is probably best done through Cursors. A cursor is essentially a pointer to a position in an ordered data structure. Usually you add virtual positions off the start and off the end to handle empty structures. It supports Operations to check if it is at the start or end, move left or move right, read (and possibly modify) the current element, delete the current element (moving in a defined direction) and insert to the right (and maybe also left although you don't need it). These also make sense for structures like AVL trees, so that you can move backwards or forwards through the tree. A useful Operation returns a Cursor pointing to the smallest element greater than or equal to a given search term.

Finally map-like objects need a completely different Category hierarchy. Since we already have `Mappings` and `GeneralisedMappings` we could call these Maps or maybe Lookups. 

The basic operations are to add a key-value pair and lookup a key. There is a fundamental split depending on whether a key is allowed by there more than once. If it is, lookup should probably return an Iterator over the values.  Otherwise these pretty much parallel the `GeneralisedSet` data structures. 

## Constructors

One advantage of getting this stuff right is that Constructors should work well for you. Something like `Container( IsQueue, 30)` should pick an implmentation and make you a queue with capacity 30. `GeneralisedSet( IsOrderedGeneralisedSetWithDeletion, <list of data> )` should make you an AVL tree or something similar initialised with the given contents. 


