I'm gonna call the Monte-nature "Kamonte". Let's talk a little bit about what that should mean.

# Object Coherence

Objects should generally look like each other, and a coder shouldn't have to second-guess method names and behavior.

## Collection Methods

Here are some methods that collections should have, if those methods have reasonable semantics for the collection in question.

* ``size() :Int``: number of elements in the collection. Preferably O(1).
* ``_makeIterator()``: an iterator over the collection's contents. Only makes sense for ordered collections.
* ``asSet() :Set``: a ConstSet of elements in the collection.
* ``asList() :List`` a ConstList of elements in the collection.
* ``asMap() :Map``: a ConstMap of key-value pairs in the collection, using the same keys and values as an iterator would use.
* ``contains(needle) :Bool``: whether the given object is in the collection, using standard equality. Might test keys, values, or elements, depending on what makes sense for the collection; ``containsKey()`` or ``containsValue()`` could be provided for more specificity. Collections should document whether they are O(1), O(log n), or O(n).
* ``snapshot()``: an immutable copy of the collection. COW, etc.
* ``diverge()``: a mutable copy of the collection. Just being a mutable cell is acceptable.

# Idioms

## Use Regions for Membership

When performing a membership test on a range or union of ranges, use a region instead of a set. Regions have very good asymptotic performance for these tests.

## Unresolved

Should accumulation be done with a final binding to a FlexList, or a variable binding to a ConstList?