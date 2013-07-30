## Motivation

ClojureScript brings the sophisticated semantics of a world-class
production language (Clojure) to the world's dominant deployment
platform (JavaScript, especially running in the browser).

ClojureScript enables browser development that is cheaper, leaner, and
more performant than JavaScript (and "slightly enhanced JavaScript"
alternatives), and brings the possibility of sharing code between
client and server side development.

## What We Will Cover

In this talk, we will begin with the semantics of
[edn](https://github.com/edn-format/edn) and [Clojure](http://clojure.org/), and why you
might want to build programs with them.  We will then move into areas
specific to ClojureScript:

* How Clojure's semantics map to JavaScript's capabilities
* Targeting the Google [Closure Compiler](https://developers.google.com/closure/compiler/) for whole-program optimization
* Bootstrapping Clojure in JavaScript
* Calling JavaScript libraries
* Connecting browsers and REPLs

Finally, we will put the pieces together, showing substantial browser
applications written entirely in ClojureScript, and a brief tour of
the [Pedestal](http://pedestal.io/) framework for web applications.
