The following guidelines should be followed for all contributions to Biocaml. This will assure API uniformity, an essential requirement for a large library with many users. Some of our coding style guidelines follow those of [Core](https://ocaml.janestreet.com/?q=node/28).

**General**
Please respect the [Caml programming guidelines](http://caml.inria.fr/resources/doc/guides/guidelines.en.html) except at places you have a good reason not to.  In particular:
- for readability on all devices, lines of code and comments should _not_ go beyond the 80th column;
- tabs should not be used;
- [trailing white space](trailing white space) should be removed;
- regular indentation is by **2** spaces;
- indent `let x = e1 in e2` as
	<pre>
	let x = e1 in
	e2
	</pre>
- do not use `let _ = e1 in e2`, prefer `e1; e2` (use `ignore(e1)` if `e1` returns a value);
- prefer pattern matching to `List.nth` whenever possible.

**t comes first**  
Many functions primarily regard a data type t, and take additional arguments. For example, `List.fold_left` and `List.map`. It is often useful to have the `t` come first and often last, but there is no best choice. The guideline is to have the t come first. The main benefit of this is that we avoid thinking about the issue again.

**error handling**  
Please see the [RFC on error handling](https://github.com/biocaml/biocaml/wiki/Error-Handling).

**to_t vs of_t**  
Type conversion functions translate a value of type `foo` to a value of type `bar`. The question arises of whether to call this function `bar_of_foo` or `foo_to_bar`. Firstly, note that the OCaml community virtually always defines a module for any given type. For example, the type of lists are in a module named `List` and the type itself is called `t`, and similarly we have `Array.t`. Given that we also follow this style, the question is whether to define `Foo.to_bar` or `Bar.of_foo`. It is often the case that the reversion conversion is also possible, so one must also choose amongst `Bar.to_foo` or `Foo.of_bar`.

One possibility is to always prefer `of_` over `to_`. Unfortunately, this does not work because then you have to define `Foo.of_bar` and `Bar.of_foo`, causing modules `Foo` and `Bar` to be mutually recursive. Mutually recursive modules are not supported in OCaml (unless they are in the same file but that is too restrictive for this purpose).

Our guideline is:
* Avoid the issue altogether by supporting conversions to a general purpose `stream` type. Then every module `Foo` has functions `Foo.of_stream` and `Foo.to_stream`. This also limits the combinatorial number of functions that have to be provided. You do not need N*2 conversions between N data structures, just N between every data structure and stream.
* If converting to stream is not viable, and the conversion is possible in only one direction, say from `Foo.t` to `Bar.t`, then prefer `Bar.of_foo` over `Foo.to_bar`. The choice is basically arbitrary, but a slight justification is that when doing such a conversion you care more about the resulting type than the originating one. Thus, the function should be in the resulting type's module.
* If converting to stream is not viable, and the conversion is needed in both directions, then consider whether one data structure is generally more important. If `Foo` is more important then prefer `Foo.of_bar` and `Foo.to_bar` over `Bar.of_foo` and `Bar.to_foo`. If both are equally important, the choice is arbitrary.
