Computational biology frequently deals with very large datasets. Thus, it is basically a requirement to support a streaming interface for data structures whenever possible. Stream programming can be done in a large variety of styles, and there are a wide range of OCaml libraries supporting it in various ways. Here, we outline the desired features, and propose a design that should be followed by all Biocaml modules regarding linear data structures.

### Expected features

1. Low memory footprint
2. Compatibility with cooperative threads (Lwt and Async)
3. Usable with exceptions and result monads
3. Higher order combinators to fold/map/filter data easily
4. Reasonably easy access to newcomers
5. High performance

### Current proposals

**Transforms** Transforms are data structures representing a buffered mapping between inputs and outputs. Transforms can be composed and are run step by step, which means they can be used from all threading models. They can be considered a low-level basis on top of which many other interfaces can be built.

**Monadic style** The [future](https://github.com/agarwal/future) library proposes a signature that abstracts over threading monads (including sequential execution, Lwt and Async), and proposes IO functions.

