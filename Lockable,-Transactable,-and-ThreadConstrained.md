# Lockable
## The Lockable API provides `lock()` and `tryLock()` methods which obtain (or attempt to obtain) a hold on a structure.

The hold may or may not be exclusive.  The return value is a Transaction (or null if tryLock() fails), whose close() method releases the hold.

Lockable provides methods for producing Lockables from other java's ReentrantLock and ReentrantReadWriteLock.  It also provides methods to combine multiple Lockable structures in a way that enables the atomic obtaining of all the locks without the possibility of deadlock.

Lockable publishes the getCoreId() method which returns an object that enables callers to reason on the relationship between the locking mechanisms of different Lockables without exposing the locking objects themselves.

# Transactable
## The Transactable API is a logical (but not technical) extension of Lockable that explicitly manages a lock that may or may not be exclusive.  Transactable provides `lock(boolean write, Object cause)` and `tryLock(boolean write, Object cause` methods instead of simple lock() and tryLock().  The use of these methods is similar with the addition of a boolean parameter to specify whether the lock to be obtained should be exclusive or not, and a cause object for causable linking of changes (see the [[Causable|Causable]] API).

# ThreadConstrained
## Both Lockable and Transactable extend ThreadConstrained, which publishes the getThreadConstraint() method whose return value represents the constraint on the structure of what threads it can be modified (and potentially fire events) on.

ThreadConstrained allows callers to do things like:
* Create safe wrappers around structures which fire their events on a single given thread to avoid modification of unsafe structures by multiple threads
* Determine whether a structure is immutable (via the ThreadConstraint.NONE constant)