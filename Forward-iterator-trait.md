`"Forward"` is an interface for dealing with forward iterators.

This is the main iterator trait. All available iterators should implement at least this trait.

*Supertraits*: [`"Any"`](https://github.com/miRoox/LazyList/wiki/Any-iterator-trait)

## Required methods

#### `"Next"[]`

Advances the iterator and returns the next value.

Returns [`Nothing`](http://reference.wolfram.com/language/ref/Nothing.html) when iteration is finished.

## Provided methods

#### `"SizeHint"[]`

Returns the bounds on the remaining length of the iterator.

The default implementation returns `Interval[{0,Infinity}]` which is correct for any iterator.

#### `"Collect"[]`

Returns a list of all items in the iterator.
