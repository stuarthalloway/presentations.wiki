## Overview

You can program with high agility and end up with a robust, maintainable program.  This talk will show you how to use [Clojure](http://clojure.org) and [spec](http://clojure.org/about/spec) to write programs that behave as expected, meet operational requirements, and have the flexibility to accommodate change.

## Detailed Abstract

This talk demonstrates an approach to agile development of robust programs using [Clojure](http://clojure.org) and [spec](http://clojure.org/about/spec).

With Clojure, you can rapidly develop robust and reusable programs using

- [interactive development](http://clojure.org/about/dynamic) at the REPL
- [immutable data and pure functions](http://clojure.org/about/functional_programming)
- [code as data](http://clojure.org/about/lisp)

Clojure's new spec library augments these approaches. Developing with spec is *declarative*, *predicative*, *layered*, *robust*, and *integrated* with Clojure.

Spec is *declarative*. As with type systems in static languages, spec lets you make declarative statements that communicate and document data, function arguments, and returns.

Spec is *predicative*. You can declare predicates about data, about function arguments and returns, and even function semantics. This overlaps not only with type systems, but also with validations that are often done with costly bespoke tests and runtime checks.

Spec is *layered*. Spec does not require any specific workflow or program shape, and in particular is compatible with iterative and incremental development.

Spec supports *robust* programs via automatic generative testing. Given specifications, spec can write [generative tests](https://github.com/clojure/test.check) for you, generating a volume of tests limited only by your CPU time, not by what you are able to write and maintain by hand.

Spec is fully *integrated* with Clojure. As you develop your program, you have interactive access to spec-driven documentation, validation, destructuring, conformance checking, sample data, testing, and program
instrumentation.

## Related Content

* This talk builds on the ideas presented by Rich Hickey in [Clojure Made Simple](https://www.youtube.com/watch?v=VSdnJDO-xdg) at JavaOne in 2015.