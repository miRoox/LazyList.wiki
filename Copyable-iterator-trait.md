`"Copyable"` is a common trait for the ability to explicitly duplicate an iterator.

**DO NOT** implement this trait if the iterator manages exclusive resources.

*Supertraits*: [`"Any"`](https://github.com/miRoox/LazyList/wiki/Any-iterator-trait)

## Provided methods

#### `"Copy"[]`

This method returns a copy of the value.

The default implementation copies the entire data field of the iterator.