# Technical in depth

## Definitions
+ `RI` refers to the [Requirements & Ideas] part of the wiki, all definitions there apply here.
+ `API` refers to Application Programming Interface.
+ `DBMS` refers to a database management system.
+ `RDBMS` refers to a relational-DBMS.
+ `noSQL` refers to a non-SQL based DBMS, commonly a document or object based DBMS.
+ `BFI` refers to Background File Indexing.

## Indexer

+ [ ] Implement indexer.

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
 - [ ] [sqlite](http://www.sqlite.org/): `RDBMS`
   + Most widely used embedded self-contained `RDBMS`.
   + Can index & use memory.
   + `C/C++` `API`
   + Has 2 different `Rust` `API`s, both under active development:
     - https://github.com/dckc/rust-sqlite3
     - https://github.com/linuxfood/rustsqlite
 - [ ] [ejdb](https://github.com/Softmotions/ejdb): `noSQL`
   + `C` `API`
   + no `Rust` `API`
 - [ ] [UnQLite](http://unqlite.org/features.html#kv_engine): `noSQL`
   + `C` `API`
   + no `Rust` `API`
   + Can index in memory
   + http://unqlite.org/forum/document-store-performance-indexes

More on `noSQL` databases: http://www.bigdata-madesimple.com/a-deep-dive-into-nosql-a-complete-list-of-nosql-databases/

### Watcher

The `watcher` is the part of the indexer that observers the system and FS for changes, i.e: file creation, destruction, modification, etc. The indexer is interested in meta-data, mime-types, etc. - not the actual contents. Query terms of most relevance are names and rather than for example the genre of a song. It is unlikely that there exists a cross-platform library for this, so some platform dependent hooks might be necessary to create.

+ [ ] Find cross platform library for tracking FS changes.
+ [ ] Write one.

The `watcher` should also take care of package managers and changes in the list of programs installed.

#### File Altercation Monitor (FAMD)

FOSS Indexers of interest:
+ http://docfetcher.sourceforge.net/en/index.html (Win, OS X, Linux), problematic, EPL, not GPL3 compliant, dont use source code!
+ http://locate32.cogit.net/ (Win), BSD license.
+ https://wiki.gnome.org/Projects/Tracker/WhatIsTracker (Nix), probably uses `BFI`, GPL2
+ http://en.wikipedia.org/wiki/Recoll (Nix), using inotify & cron == scheduling, can use `BFI`. Lessons on multithreading! GPL.
+ http://en.wikipedia.org/wiki/Strigi (Nix, Win), LGPL, interesting: suspend on low battery, etc.

Stack overflow question:
+ http://stackoverflow.com/questions/28227352/background-file-indexer-win-nix-crossplatform

How to track changes:
+ http://en.wikipedia.org/wiki/File_Alteration_Monitor, NFS aware == great for network
+ http://www.linuxdevcenter.com/pub/a/linux/2004/12/16/fam.html
+ http://en.wikipedia.org/wiki/Inotify (Linux only)
+ http://en.wikipedia.org/wiki/Gamin (Linux => Inotify, FreeBSD => kqueue)
+ http://en.wikipedia.org/wiki/FSEvents (OS X > 10.7 (Lion), target >= Yosemite 10.10)
+ http://en.wikipedia.org/wiki/Libevent (Platform Independent!)
+ Even better: https://github.com/facebook/hhvm/issues/2047
+ Winner: https://github.com/libuv/libuv, used by rust via `libgreen`.
+ Or not... unfortunately, `libuv` doesn't expose enough events. https://github.com/emcrisostomo/fswatch is close, but that's not enough either, it doesnt support Windows.
+ BSD only has `kqueue` which is severely limited in the amount of files it can track. https://github.com/dmatveev/libinotify-kqueue is a reasonable fix - the current issues the fix has doesn't affect the events that we are most interested in.
+ Will need to roll own library, first order of business.

### Index `API`:

+ [ ] Define an `API` for custom plugins and programs to add to the index, but don't confuse it with FS index.

### Query `API`:

+ [ ] Define an `API` for searching in the index - this is more than just the raw index, higher level search functionality should be exposed.

<!-- references -->
[Requirements & Ideas]: Requirements-&-Ideas
<!-- references -->