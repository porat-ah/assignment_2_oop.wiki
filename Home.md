# The Algorithm : 
***
the algorithm for moving the agents is inspired by greedy .
we chose this algorithm because of his simplicity 
,his efficiency [O(n+m) (for every agent) when: n = the number on nodes | m = the number of targets]
and because he is easy to code .

## pseudo code:
```
while the game is still running : 
     for every agent : 
     calculate the distance from his node to all other nodes.
     for every target:
          if this target isn't any other agent target:
               calculate is value by dividing his distance by his value.
     find the lowest value .
     calculate the shortest path from the agent node to the target . 
     set target as this agent target
```