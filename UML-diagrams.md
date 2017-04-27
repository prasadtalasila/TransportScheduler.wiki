We are better off having the following UML diagrams drawn using [PlantUML](http://plantuml.com).

1. [Package diagrams](http://plantuml.com/class-diagram) see package diagrams section of the linked page.
1. [Sequence diagrams](http://plantuml.com/sequence-diagram)
1. [State diagrams](http://plantuml.com/state-diagram)
1. Activity diagrams - [legacy](http://plantuml.com/activity-diagram-legacy), [beta](http://plantuml.com/activity-diagram-beta)

### Package diagrams ###
Elixir module becomes a UML package

1. Module dependency chart for all modules without external dependencies
1. Module dependency chart for all modules including external dependencies


### Sequence diagrams ###
Each module becomes an object, each Elixir process bounds a set of related modules used, each function call becomes a message in the sequence diagram.

1. Network initialization
1. Network update
1. Itinerary search query
1. Recovery of a crashed station process

See [example diagram](http://wsmoak.net/2015/10/24/connect-four-elixir-part-2.html)    

### State diagrams ###

1. Input parser
1. Network controller
1. Transit station
1. Station supervisor
1. Query collector
1. User Preference Filter

#### References ####
1. PlantUML [online server](http://www.plantuml.com/plantuml/uml/SyfFKj2rKt3CoKnELR1Io4ZDoSa70000)
1. Advice on [Elixir forum](https://elixirforum.com/t/tools-for-software-diagrams/316/18)
1. [mermaid](http://knsv.github.io/mermaid/) - Text-based diagram editor