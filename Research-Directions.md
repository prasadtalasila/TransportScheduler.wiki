
* Include the ideas of Dijkstra's termination condition for ending diffusion computation.
* Include the ideas of Dijkstra's diffusion computation to complete one-to-many and many-to-many profile queries.
* The user preference is not only transport method (mode) but also time band, via place, weather and so on. The author should indicate how to reflect these preferences in this algorithm.
* The transfer time is very different by user situation, such as elder people, first time visit or not, and so on. Then the author should indicate how to consider in this algorithm for these user situation.
* Elixir has rich Actor libraries. Libraries such as [workerex](https://github.com/sasa1977/workex), [flowex](https://github.com/antonmi/flowex), [exactor](https://github.com/sasa1977/exactor).
* [flowex](https://github.com/antonmi/flowex) introduces Railway Flow-based Programming to Elixir. More details on railway oriented programming are available from [Scott Wlaschin](https://fsharpforfunandprofit.com/rop/).
* There are parallels between ROP, diffusion computation and cell model proposed by us.
* Compare the Pregel/Giraph - think like a vertex model and the Actor model used in TransportScheduler
* Explain TransportScheduler as a [Bulk Synchronous Parallel](https://en.wikipedia.org/wiki/Bulk_synchronous_parallel) with no synchronization requirement. Clearly articulate the benefit obtained for giving up on the synchronization requirement.

