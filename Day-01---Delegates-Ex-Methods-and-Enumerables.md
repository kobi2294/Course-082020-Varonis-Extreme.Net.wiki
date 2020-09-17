## Day 01 - Delegates, Events, Extension Methods and Enumerables
### Projects:
|     |     |
| --- | --- |
| [Fun With Delegates](https://github.com/kobi2294/Course-082020-Veronis-Extreme.Net/tree/master/Day%2001/FunWithDelegates) | Historical walk through the evolustion of Delegates and Events | 
| [Fun With Extension Methods](https://github.com/kobi2294/Course-082020-Veronis-Extreme.Net/tree/master/Day%2001/FunWithExtensionMethods) | Quick Intro to Extension methods |
| [Fun With Enumerables](https://github.com/kobi2294/Mataf/tree/master/Day%2001/hello-angular) | Historical Walk through the evolution of `IEnumartor` and `IEnumerable` to `yield return` |

### Delegates
* We talked about the fact that a delegate inludes a function pointer and a reference to the target instance
* We have seen how we declared delegates in .net 1 using the `delegate` keyword.
* We have seen how to instantiate a new delegate ".net 1" style
* We have seen how .net 2 allowed us to remove the `new` keyword when creating a new delegate
* We have seen how .net 2 allowed us to create anonymous methods
* We moved on to .net 3 and used lambda expressions instead of anonymous methods
* Finally we used the .net 4 `Action` and `Func` classes instead of declaring a delegate type

### Events
* We talked about `Multicast` delegates that allow to chain a collection of delegates into a single instance
* We talked about the immutablity of the Delegate instance
* We used the same concept to create `event`

### Extension Methods
* We created a static class and a static method inside it
* We have seen how to add a new invokation syntax by adding the keyword `this` to the first parameter of the method
* By using extension methods, we saw that we can create `Fluent APIs` which are much more readable

### Les Enumerables
* We have seen how `IEnumerator` was defined in .net 1 and the contract that goes along with it
* We have implemented our own `IEnumerable` that serves as a factory of out custom `IEnmuerator`
* We have seen how .net 2 added generic interfaces that inherit from the original ones
* We noticed the `IEnumerator<T>` also implements `IDisposable` to indicate that the enumerator should be disposed
* We saw that `foreach` in .net is actually a compiler shortcut to creating an enumerator, looping over it, and disposing it
* We used the .net 3 shortcut syntax `yield return` to let the compiler create full `IEnumerator` and `IEnumerable` pairs for us
* We discuessed the `deffered` nature of the the `yield return` enumerators, where the body of the function is not called until a foreach is executed on it.
* We saw that the deffered method only runs until the next `yield return` at each iteration.
