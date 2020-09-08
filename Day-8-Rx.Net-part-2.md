## Day 8 - Reactive X - Part 2

### Problems with Implementation of `IObserver` and `IObservable`
* `IObservable`
    - We need to implement a new class for each **event handler**
    - We need to make sure the after `OnCompleted` or `OnError` are called, other notifications are ignored
* `IObservable`
    - You must check for null in the `Subscribe` method
    - You must dispose of subscription when observer throws error in `OnNext`

### Benefits of using `Observable.Create`
* You do not need a dedicated type, it always creates `AnonymousObservable`
* You can return either an IDisposable, or Action. If you return an action, it will be wrapped by an IDisposable that calls the action on Dispose

### Observables of void
* In `RxJS` you can create an `Observable<void>` to indicate a stream that has events with no values (when you only interested the fact that an event has occured but there is no carried data)
* In `TPL`, `Task<T>` is derived from `Task` which is a task with no result.
* What if we want an observable with no values, in C#? we can't use `void` as type parameters, and there is no "non generic" version of `IObservable<T>`?
    - Rx.Net defines the structure `Unit` as replacement for `void`, so we use `IObservable<Unit>`

