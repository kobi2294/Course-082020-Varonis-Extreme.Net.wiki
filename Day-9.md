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
    * 


    


