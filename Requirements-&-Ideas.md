# Requirements

**This page is no-where near completion or its final version, this is just a draft.**

# Definitions
+ The spotlight feature under **[OS X Yosemite]** is henceforth known as `spotlight`.
+ The **[flashlight]** plugins project and community is henceforth known as `flashlight`.
+ The project, whatever it is called is simply called `project`.
+ The system refers to either the operating system (OS) or desktop environment (DE) depending on context.
+ The systems default or configured file-system `finder`/`explorer` is called `finder`.

# Labels
+ **Core** features are marked with **(C)**.
+ Features not of core nature but that are **necessary** are marked with **(N)**.
+ **Optional** or otherwise non-core features are marked with **(O)**.
+ **Technical** requirements are marked with **(T=X)**, X being a list of requirements necessitating this requirement.

***

# 1. Relating to further development in spotlight
1. **(C)** Improvements added in spotlight should as much as possible be "added" to `project`.

# 2. L&F (Look and Feel)
1. **(C)** By default, users on all platforms should experience a similar L&F to that of `spotlight`.
2. **(O)** Users may configure to have the system L&F.
3. **(T=2.2)** System L&F requires that L&F library/engine be system aware. Due to the in-feasibility of covering all the various desktop environments (OS X, Gnome, KDE, Win, ...), a library that abstracts necessary parts should be used.

# 3. FS
1. **(C)** Users should be able to search FS for files, folders both locally and via network.
2. **(C)** Once a file is marked, relevant (depending on mime, etc.) preview information should be presented.
3. **(C)** FS access should be done with performance in mind.
4. **(C)** Once an FS entry is "selected", the file or folder should either be opened with finder or opened with the associated program for the type.
5. **(T=3.3)** Will require some sort of index driven by some sort of daemon.
6. **(T=3.1-4)** Will require some system specific implementations, especially opening with the right associated program or finder.
7. **(T=3.3, 4.1)** Given the fact that it is not guaranteed that all systems have an indexer running, it is necessary to create a cross-platform indexer that listens for changes in the FS, it is simply too costly (performance wise) to search the entire FS for a query. The indexer must store its data somehow, which requires a database - and since one can't expect there to be one installed on every system, it should be shipped in releases. Data locality and indexing performance is key.

# 4. Application launcher
1. **(C)** Users should be able to search for applications and launch them.
2. **(C)** Users should be able to reach system preferences and settings.
3. **(T=4.1-2)** Systems vary in how applications are stored, where they are stored and have different package managers, this will require specific implementations for each (most) system(s).

# 5. Searching
1. **(C)** Partial matches should be shown in search results.
2. **(N)** In-word fuzzy searching like sublime text does should be supported.
3. **(N)** Searches should be savable for latter occasions.

# 6. Plugins & Tools
1. **(N)** Basic tools should be supported directly via project, such as calculators, etc.
2. **(C)** Plugins which extend the functionality of project by the community should be enabled.
3. **(C)** Plugins should be easy and effortless to make.
4. **(T=6.2-3)** Will require interpreted language (e.g: javascript, python) with rich API.
5. **(N)** Project should out-of-the-box ship many commonplace plugins such as searching Wikipedia, etc.
6. **(O)** Community plugins should be installable directly via the projects search interface like package control of sublime text allows.
7. **(O)** Use `flashlight` and adhere to their API if possible.

# 7. Preferences
1. **(C)** The projects preferences should as much as possible be configurable directly from the search interface.
2. **(N)** For non-power-users, a normal preferences interface should exist.

<!-- references -->
[OS X Yosemite]: http://www.howtogeek.com/200660/learn-how-to-use-os-x%E2%80%99s-spotlight-search-like-a-champ/
[flashlight]: http://flashlight.nateparrott.com/
<!-- references -->