WIP here will be a page explaining relationships between Series, Rx, Ix, etc

Scratch pad and thoughts dump about cursors, enumerators, and observables.

* Spreads's Cursors are in the pull category.
* Enumerator is an object that we *take* from a sequence and consume a sequence by *asking* it for data,
while an observer is an object that we *give* to a sequence and ask the sequence to *give* us data whenever it has it.
* Push-pull has nothing to do with some internal property of a sequence, it is just a way to consume that sequence.
* Enumerators and observers consume data in forward direction only.
* A cursor is a mathematical functions (slide 6). (TODO a base cursor must inherit from series and return itself or clone of itself on a different thread, as is Enumerable's Iterator implementation)
* A cursor is a way to transform and navigate sequences, not to consume sequences. E.g. MN/MP are used for shift/lag transform. The fact that Cursor's MN is the same as IEnumerator's MN is OK, a Cursor is an IEnumerator. In C++, there are many Iterators from forward only to more advanced ones, and Cursor would be the most advanced - MoveAt(key, Lookup) and GetAt() are only possible for navigable sequences.
* Async consumption of series (both IAsyncEnumerable and IObservable) is not related to cursors. We separate the two functionalities and must keep async consumption functionality at the base class Series.
* MNA must be implemented via MN + some awaitable trigger to retry MN.
* IObservable should be initially implemented as a ThreadPool task that gets a cursor, iterates over it and pushes available values to an Observer, awaiting for MNA until it returns false (this is already done in base Series).
* Navigation ability of cursors *should* be used only for series transformation, not consumption. E.g. instead of (MoveLast + MovePrevious) for reverse iteration we should define a `Reverse()` transformation that could be consumed as IAsyncEnumerable or IObservable (in forward manner, reversed from original). Note that this particular Reverse() transformation could not return a Series because of key ordering, but it returns a sequence. However, there is nothing wrong to use MovePrevious and other cursor methods directly if one works directly with cursors.

* Rx: since the basic interfaces are defined in .NET, Rx could be used directly with Spreads. TODO reactive streams: our own vs [github](https://github.com/reactive-streams/reactive-streams-dotnet/) interfaces.
* Ix: won't add it as a binary dependency to the Core project. Instead, in the Extensions project add Ix() extension method that converts Spreads's IAsyncEnumerable to Ix's one. Ix is slow compared to Spreads because it always uses MNA, instead of (MNB->MN->MNA) in Spreads, so fallback to Ix functionality implies that performance is not an issue.

TODO review EM talks and the Stanford [paper](http://csl.stanford.edu/~christos/pldi2010.fit/meijer.duality.pdf) referenced in the intro blog post. Make a table similar to the one from the slides, but add comparison with Spreads and include batching. (EM talks about streams, which are ephemeral, and therefore the way of consuming them is actually the way to materialize them - they are coupled. We think about series as persistent sequences, they exist per se, they are cold observables in Rx slang, and the way of consuming them is a matter of convenience. All lazy transformations are backed by materialized source series, therefore they are just "lazy" but not ephemeral, they are "views" over persistent series. Need to think and elaborate on this more).

Regarding ephemeral vs materialized: the words IEnumerable and IObservable are actually adjectives - some thing that could be enumerated over or observed. The "thing" itself is out of scope in Ix/Rx. In Spreads, we provide both ways and focus on the "thing" that is later consumed in any way.