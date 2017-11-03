#### Proposed Architecture after refactoring:  

The changes in the new re factored and modified architecture are as follows:

* The NetworkConstructor basically acts as the interface between the ets tables of the applications ( station code -> pid table, active query table, QC pid table), hence all interaction with these tables by other modules occur through the functions defined by the Registry behavior which the NetworkConstructor Implements.

* To decouple the station for its various dependencies all dependency modules have to be explicitly passed to the Station at the time of initialization. This helps in giving a more logical and independent view of the station functionality while facilitating a more streamlined testing paradigm.