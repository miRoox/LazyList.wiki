The iterator framework provides a lightweight extensible typed object system. Every iterator has type, which determine the private data and methods of the iterator object. A trait describes an abstract interface that types can implement.

## Basic usage

Use `CreateIterator` to create an iterator and `@` to access iterator methods. For example:

```mathematica
i=CreatIterator["Successors", NextPrime, 2]@"Take"[10];
i@"Collect"
(*Out[]= {2, 3, 5, 7, 11, 13, 17, 19, 23, 29}*)
```

## [Traits](https://github.com/miRoox/LazyList/wiki/Iterator-traits)

* [`"Any"`](https://github.com/miRoox/LazyList/wiki/Any-iterator-trait)
* [`"Copyable"`](https://github.com/miRoox/LazyList/wiki/Copyable-iterator-trait)
* [`"Forward"`](https://github.com/miRoox/LazyList/wiki/Forward-iterator-trait)
* [`"Peekable"`](https://github.com/miRoox/LazyList/wiki/Peekable-iterator-trait)
* `"Bidirectional"`
* `"ExactSize"`

## Types

* `"Empty"`
* `"Constant"`
* `"Once"`
* `"List"`
* `"Range"`
* `"Stream"`
* `"Successors"`

## Operations

