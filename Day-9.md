## Side Effects, Logging and Debugging
* The `Do` Operator
    * Cold observables example
    * Used mostly for Debugging and Logging
* Creating our own `Log` Operator

## Repeat 
* Cold example

## Observable Temperature
* Use subjects as **HUB** (demo of many to many relations)
* Note that a subject also "warms" the observables it subscribes to
* Subject completes when one observables completes - not all
* Turning Cold into Hot
    * Use Subject, it serves as a hub and also warms the observable
    * Use Publish, which serves as a hub but does not warm the observable, then use Connect
    * PublishBehavior (Publish(initialValue))
    * Automatic Connect and Disconnect
        * The `RefCount` Operator
* turning Hot into Cold
    * The `Replay` Operator

## High Order Observables
* We have seen `SelectMany` also known as `FlatMap` and `MergeMap`
* To avoid the context of the original observable, use another signature
* The clear the code - use the query syntax

## Aggregation
* Sum, Count, Max, ToList - **All reactive!!!**
* Scan and Aggragate

## Partitioning and Combining
* The `Zip` Operator
* The `CombineLatest` Operator
* The `WithLatestFrom` Operator
* The `Concat` Operator
    * Mind the Temperature!
* The `Merge` Operator
* Higher Order `Merge` and `Concat`
* `Switch` Operator
* The `Amb` Operator (Race)

## Grouping 
* `GroupBy` operator
* `Buffer` and `Window`

## Time Operators
* The `Delay` Operator
* The `Throttle` Operator
* The `Sample` Operator
* `ObserveOn` Operator

## The RxDisposables
* Empty disposable
* Disposable.Create










    


