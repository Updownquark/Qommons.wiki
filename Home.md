The Qommons library contains many different APIs and tools that I've had use for at some point.

It includes formal, fleshed-out, documented APIs like:
 * [BetterCollection](https://github.com/Updownquark/Qommons/wiki/BetterCollection-API) and [BetterMap](https://github.com/Updownquark/Qommons/wiki/BetterMap-API)
 * [Causable](https://github.com/Updownquark/Qommons/wiki/Causable) and [Stamped](https://github.com/Updownquark/Qommons/wiki/Stamped)
 * The [Qonfig](https://github.com/Updownquark/Qommons/wiki/Qonfig) configuration language
 * [Collection Adjustment](https://github.com/Updownquark/Qommons/wiki/Collection-Adjustment)

It also includes many utilities only thus-far documented in code, including:
 * The Lockable and Transactable APIs, which provide a specification for lockable and transactable structures
 * A serial JSON library that can parse and write JSON structures similar to the SAX API for XML.
 * An OSGi API for running applications built to the spec of eclipse's OSGi build system.
 * Utilities to support randomized generative testing
 * The BetterFile API, an alternative API to java.io.File that supports representing all of the following (and potentially more) similarly:
    * Files on the local file system
    * URL resources
    * Entries in archive files (zip, tar, gzip)
    * Remote resources accessed via SFTP
    * Memory-based file-like structures in a directory-system-like hierarchy
 * A simple but advanced CSV parser
 * Code utilities, such as tuples, or interfaces parallel to Java's functional API that can throw exceptions
 * A utility for configuring advanced command-line argument parsing
 * The Colors class, containing constants for all HTML colors and more, plus utilities for parsing, representing, and modifying them
 * Debugging utilities, such as LambdaUtils, which can easily create simple functional instances that print nicer and have some other nice properties
 * Primes, a utility for generating the prime number sequence or factorizing integers
 * ProgramTracker, a utility for tracking performance
 * ElasticExecutor, a multi-threaded execution service
 * QommonsTimer, a powerful and efficient utility for executing tasks periodically or for offloading tasks to a separate thread

And these are only the highlights.
