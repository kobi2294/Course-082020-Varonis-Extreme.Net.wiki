## Day 8 - Reactive X - Part 2

### Problems with Implementation of `IObserver` and `IObservable`
* `IObservable`
    - We need to implement a new class for each **event handler**
    - We need to make sure the after `OnCompleted` or `OnError` are called, other notifications are ignored
* `IObservable`
    - You must check for null in the `Subscribe` method
    - You must dispose of subscription when observer throws error in `OnNext`



