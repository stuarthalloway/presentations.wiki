## Abstract

Clojure and Datomic provide a compelling feature set for ETL jobs:

* full access to the power of the JVM
* [data-oriented functional programming](http://clojure.org/about/functional_programming)
* [interactive, dynamic development](http://clojure.org/about/dynamic)
* a powerful, dynamic specification language in [Clojure.spec](http://clojure.org/about/spec)
* careful separation of concerns via [transducers](http://clojure.org/reference/transducers)
* ubiquitous strong [namespaces]()
* [reified transactions](http://blog.datomic.com/2015/12/reified-transactions.html)
* a [universal schema](http://docs.datomic.com/schema.html)

In this talk, I will explore how Clojure and Datomic can be used for ETL by converting the [MusicBrainz dataset](https://musicbrainz.org/) from SQL to Datomic.

## Resources

* [Slides](https://github.com/stuarthalloway/presentations/raw/master/Conj_2016/ETL.pdf) from Nov 2016
* [Code](https://github.com/Datomic/mbrainz-importer)