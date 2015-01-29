# Technical Requirements in depth

## Definitions
+ `RI` refers to the [Requirements & Ideas] part of the wiki, all definitions there apply here.
+ `API` refers to Application Programming Interface.
+ `DBMS` refers to a database management system.
+ `RDBMS` refers to a relational-DBMS.
+ `noSQL` refers to a non-SQL based DBMS, commonly a document or object based DBMS.

## Indexer

The indexer is what finds stuff on the users system and networks and indexes them into something that the UI then can search and display to the user.

It should be runnable as a stand-alone program and provide an `API` that other applications can search, add to and, and the `API` should itself provide an `API` for querying.

### Storage

+ As denoted in `RI`, the index that is composed must be stored somehow, and efficiently, both in terms of space and in terms of speed. Furthermore, `DBMS` can't be expected to be the same or even exist across various systems. The `DBMS` that backs the indexer must therefore be shipped with the project and thus must be light-weight enough to justify its existence. Just because modern computers have more and more RAM & disk space doesn't mean that it should be needlessly wasted.
The `DBMS` of choice must therefore be/have:
 - lightweight
 - good indexing performance
 - good data locality
 - provide `API`s for the programming language being used for the indexer.

Some viable candidates are:
 - [ ] [sqlite][sqlite]: `RDBMS`
 - [ ] [UnQLite][UnQLite]: `noSQL`

Also to consider but less likely are:
 - [ ] [DBreeze][DBreeze]: `noSQL`
 - [ ] [siaqodb][siaqodb]: `noSQL`
 - [ ] [MongoDB][MongoDB]: `noSQL`
 - [ ] [CouchDB][CouchDB]: `noSQL`

<!-- references -->

[Requirements & Ideas]: Requirements-&-Ideas

[sqlite]: http://www.sqlite.org/
[UnQLite]: http://unqlite.org/features.html#kv_engine
[DBreeze]: https://dbreeze.codeplex.com/
[MongoDB]: https://www.mongodb.org/
[siaqodb]: http://siaqodb.com/documentation/
[CouchDB]: http://couchdb.apache.org/

<!-- references -->