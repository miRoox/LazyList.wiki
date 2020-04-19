`"Any"` is the base trait for all iterator types.

## Provided methods

#### `"Setup"[args___]`

This method is used to setup the initializer data according to `args`. It will be called when `CreateIterator[type, args……]`.

The default implementation does nothing but check whether there is no parameter input.

#### `"Dispose"[]`

This method is used to close or release unmanaged resources.

The default implementation does nothing.

#### `"SummaryItems"[]`

This method returns an association that determines the items that should be displayed on the Summary Box.

The default implementation shows the type of the iterator and whether it has been dropped.
