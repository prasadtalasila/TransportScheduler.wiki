### Proposed Work plan

#### 14-20 January 2018:  
Ensure that the Station tests pass on the Station(GenServer implementation) without the station state fsm(delay and congestion not taken into account).  
  
#### 21-27 January 2018:  
Explore the usage of Flow and GenStage in the place of GenServer implementation for possible itinerary aggregate operations. Perform stress tests on the GenServer implementation and handle any tests not handled in previous week( basically a buffer period).

#### 27 January - 3 February 2018:  
Incorporation of preferences and station delay and starting implementation of possible optimisations in Station message passing.