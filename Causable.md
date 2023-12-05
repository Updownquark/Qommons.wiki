# Causable

The Causable class is a means of connecting events.  This class makes it possible to postpone or batch work, enabling better efficiency and usability.

This is done via the Causable's onFinish() method.  This method accepts a CauseKey containing a termination listener which will be notified when a cause is finished doing its work.  onFinish() also returns a map, which can be used to store information to be used by the termination listener.  onFinish() may be called with the same CauseKey any number of times.  It will return the same map each time and the termination listener will only be called once when the cause finishes.  This enables information to be accumulated and used all at once when no more work is anticipated.

Causables can be chained.  Causable contains methods:
 * getCauses() which returns all causes (not necessarily Causables themselves) that had a role in causing the event
 * getRootCause() which returns the cause (not necessarily a Causable) which caused the entire chain of events
 * getRootCausable() which returns the non-terminated causable which caused the current chain of events
 * getCauseLike(Predicate&lt;Object>) which searches for causes in the cause chain

Typical use of onFinish() is on a cause's root Causable, as this allows the maximum amount of work to be batched.

Causable may be implemented by any class, Causable.AbstractCausable can be extended, or Causable.simpleCause() or Causable.cause() can be called to create simple Causables that do nothing more than fulfill the API.

Causables must be started and finished.  This is typically done via the Causable.use() method.  use() starts the Causable so it may be passed around and accumulate termination listeners.  use() returns a Transaction whose close() method will finish the Causable and call all its termination listeners.  A Causable can accept new termination listeners as it is invoking listeners, and these will be called after those added before the use() Transaction was closed.

The special Causable.cause(Object...) method returns a Causable that is already in use and also implements Transaction.  This allows the try/resources syntax sugar to be used.  e.g.:
```java
try(Causable.CausableInUse cause=Causable.cause(otherCause)){ // Create a cause-in-use
    // Code that uses the cause, e.g. ObservableCollection.lock or SettableValue.set
} // Finishes the cause, calling all added termination listeners
```

Causables typically may only be used on a single thread, and cannot be re-used after the use() Transaction's close() method returns.  However, such terminated or off-thread Causables may be included in the cause chain of in-use Causables for traceability purposes by using the Causable.broken() method.  This method returns a structure recognized by Causable, and is used by the getRootCause() and getCauseLike() methods.  Such chain-broken causables will not be returned from getRootCausable().

A couple of examples of Causable in use in [ObServe](https://github.com/Updownquark/ObServe):
 * The ObservableCollection.changes() method returns an observable that is not called for each event that occurs on a collection, but rather keeps track of changes that occur and fires events that represent many individual add/remove/set operations.  ObservableCollection.lock() accepts a cause, which may be anything (or null), but is intended to accept a Causable, which can connect events happening to the collection to events happening elsewhere in the application.  If no Causable is passed to lock(), the collection creates its own causable linking all events that happen within that transaction.
 * ObservableCollection.safe(ThreadConstraint) returns a collection that will only ever fire events on a certain thread or threads.  Not only will it not fire events except on those threads, but in order to obey its API, it must only *change* on those threads.  This means that changes that happen to the source collection must not be reflected in the safe collection until those changes have been fired on the safe threads.  It does this by keeping track of changes via Causable.onFinish(), then when the cause of changes finishes, updating an internal copy of the collection which reflects a view of the collection for the safe threads, then fires the changes.