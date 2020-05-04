`"Any"` is the base trait for all iterator types.

## Provided methods

#### `"Setup"[args___]`

Setups the initializer data according to `args`.

It will be called when [`CreateIterator[type, args……]`](https://github.com/miRoox/LazyList/wiki/CreateIterator).

The default implementation does nothing but check whether there is no parameter input.

#### `"Dispose"[]`

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

The default implementation does nothing.

#### `"SummaryItems"[]`

Returns an association that determines the items that should be displayed on the Summary Box.

The default implementation shows the type of the iterator and whether it has been dropped.
