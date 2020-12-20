<p align="center">
  <img width="300" height="350" src="http://2.bp.blogspot.com/-LekGNf68Zko/T9WN1KlL1gI/AAAAAAAACUk/oUtWKSVOzvA/s1600/pokemon.jpg">
</p>

# OOP Course Exercise 2: Directed-weighted graph & Pseudo-AI pokemon catching game.

# The Algorithm : 
***
The algorithm for moving the agents is inspired by a greedy algorithm.
we chose this algorithm because of its simplicity, his efficiency [O(n+m) (for every agent) when: n = the number of nodes | m = the number of targets]
and because he is easy to code.

## pseudo-code:
```
while the game is still running : 
     for every agent : 
     calculate the distance from his node to all other nodes.
     for every target:
          if this target isn't any other agent target:
               calculate his value by dividing his distance by his value.
     find the lowest value.
     calculate the shortest path from the agent node to the target. 
     set target as this agent target
```