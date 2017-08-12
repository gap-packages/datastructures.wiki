# Some notes on a possible type hierarchy for data structures

Thinking about this, I kept running into questions about what distinctions were useful to capture in the type system. Rather than try and answer these questions as I worked, this version errs on the side of making all such distinctions and we can decide later which Categories might be better merged. I have also not really worried about getting the best possible names.

My main concern is Categories -- which are defined by the Operations usable on their members and the semantic restrictions on those Operations. All of these objects probably lie in some DatastructuresFamily so they cannot be Collections or Mappings. They may be used in the implementation of Collections and Mappings, but must be wrapped.

All the objects we are interested in are normally Mutable and support ShallowCopy. They can be made Immutable, at which point many Operations will give errors.

One important Category is actually isomorphic to the existing Iterators although we might want to have a set of synonyms for both the Category and the Operations. For now I'll call it IsProducer. Objects in Isproducer have two Operations (at least). For the existing Iterators they are IsDoneIterator and NextIterator, more generally we might call them IsEmpty and Remove. In a single-threaded context, if IsEmpty returns false, the next call to Remove should return an Object.

**Aside** -- underflow handling. There are three options for Removing from an empty IsProducer object -- an  Error, returning fail, or always wrapping the returned object as a plain list, so that fail can be distinguished from a Producer producing the object fail.  For Iterators this is expressly undefined in the documentation. I'd speak for returning fail. If you want to distinguish the object fail being returned from underflow, call IsEmpty first. This doesn't work in multi-threaded context -- but even then I'd suggest simply forbidding fail as something to have a Producer produce.

A Producer should be usable in a for loop. 

The next Category is the dual of that -- a Consumer. This has just one operation Add. If you're implementing a method that needs somewhere to send a stream of objects, it wants to be passed a Consumer. 

An object which is both a Producer and a Consumer and satisfies the additional axiom that if it starts empty and finished empty after any sequence of Add and Remove operations then for each object Added, an equal Object has been returned by a subsequent Remove (and dually) could be called a GeneralisedContainer.  There are two strengthenings of this axiom that might be useful. 

* Set semantics -- so adding an Object equal to one already Added and not yet Removed is a no-op. Maybe call this a SetContainer. 
* Multiset semantics -- each object will be Removed exactly as many times as it was Added. In this case it makes sense to insist that objects returned by Remove are identical to those Added. This, I contend is a Container. Any Stack (including a GAP Plain List), Queue, Deque or DLL (if you make a choice of which end(s) to Add and Remove by default) or Priority Queue is a Container.

