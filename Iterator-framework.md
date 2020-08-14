The iterator framework provides a lightweight extensible typed object system. Every iterator has type, which determine the private data and methods of the iterator object. A trait describes an abstract interface that types can implement.

## Basic usage

Use [`CreateIterator`](https://github.com/miRoox/LazyList/wiki/CreateIterator) to create an iterator and `@` to access iterator methods. For example:

```mathematica
i=CreateIterator["Successors",Log,100]@"TakeWhile"[Positive];
i@"Collect"
(*Out[]= {100, Log[100], Log[Log[100]], Log[Log[Log[100]]]}*)
```

You can also use `/*` to chain the iterator methods:

```mathematica
CreateIterator["Successors",Log,100]/*
  "TakeWhile"[Positive]/*
  "Collect"
(*Out[]= {100, Log[100], Log[Log[100]], Log[Log[Log[100]]]}*)
```

## Implementing iterator

Creating an iterator of your own involves two steps: `DeclareIterator` with data to hold the iterator's state, and then `ImplementIterator` for it.

Let's make an iterator named `Primes`, which gives each prime number in turn.

```mathematica
(* First, DeclareIterator: *)

(* 2 is the first prime number, so we start `"Next"` at 2 *)
DeclareIterator["Primes", <|"Next"->2|>]

(* Then, we implement "Any" for our "Primes": *)
ImplementIterator["Primes", "Any", {
  "SummaryItems"[] :> <|
    "Type: " -> $IteratorType,
    "Next: " -> DynamicIteratorItem@Dynamic@$IteratorData[["Next"]]
  |>
}]

(* Implement "Forward" iterator for our "Primes": *)
ImplementIterator["Primes", "Forward", {
  "Next"[] :> Block[{item=$IteratorData[["Next"]]},
    $IteratorData[["Next"]]=NextPrime[item];
    item
  ],
  "SizeHint"[] :> Infinity
}]

(* Implement "Peekable" iterator for our "Primes": *)
ImplementIterator["Primes", "Peekable", {
  "Peek"[] :> $IteratorData[["Next"]]
}]

(* Implement "Copyable" iterator for our "Primes": *)
ImplementIterator["Primes", "Copyable"]
```

## [Traits](https://github.com/miRoox/LazyList/wiki/Iterator-traits)

* [`"Any"`](https://github.com/miRoox/LazyList/wiki/Any-iterator-trait)
* [`"Copyable"`](https://github.com/miRoox/LazyList/wiki/Copyable-iterator-trait)
* [`"Forward"`](https://github.com/miRoox/LazyList/wiki/Forward-iterator-trait)
* [`"Peekable"`](https://github.com/miRoox/LazyList/wiki/Peekable-iterator-trait)
* `"DoubleEnded"`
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

