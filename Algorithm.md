## A star
- Uses heuristics to pick which nodes to explore.

## Branch and Bound
- Uses bound as a stopping point to decrease total computation / search space.

## Heuristic function
### h1 : global critical path
- get the maximum critical path based on task dependencies.
- Definition of critical path : a group of nodes that can not be scheduled in parallel.

### h2 : local critical path
- get the local critical path based on task dependencies.

### h3 : best case scheduling from current scheduling.
- Find the best case scheduling where all task are evenly spread out throughout the different processors.




