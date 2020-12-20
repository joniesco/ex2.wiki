Welcome to the catch_pokimon game wiki!!!

![](https://en.wikipedia.org/wiki/Pok%C3%A9mon#/media/File:International_Pok%C3%A9mon_logo.svg)   

****# **About the game:****
This game is a algorithmic game whitch uses some algorithims like shortest path and "load" on directed-weighted graphs.
there are 23 levels at the game . in each level we get some agents that should run on the graph and "catch"pokemons that are sitting on the edges that connecting the nodes in the graph, each pokemon has a diffrent value .
The main goal of the game is to get the highest score which means how much "values" of pokemons we got.

about the algorithms:
 an example for a movement during the game
https://ibb.co/HhthVn3

**initilize **


How we initializes how are agents? First we will check where the most values Pokémon's are located and then we will locate our agents near them on the source node of the edge thar this Pokémon's are on.

**movements during the game **
After our agents ate there first Pokémon's they will go and look for there next potential Pokémon to eat. How they calculate which Pokémon to eat? Our algorithm works on a formula which calculates the relation between the value of the Pokémon and the shortest path to get to the Pokémon with the less edges on the way. Meaning that the agent will go to the best Pokémon value partial to the shortest path (to get to the source node of the edge that the Pokémon is located on ) multiply by the edges that the Pokémon will pass on the way. Our agents will run and run while the game is running .
 **end of the game **
-	After 30/60 seconds the  game will over and the server will tell us how much points we got - calculating how much Pokémon's we collect (by there values)

Scores we got:
score	level
147	0
526	1
275	2
7785	3
236	4
686	5
79	6
387	7
166	8
534	9
210	10
1024	11
79	12
259	13
134	14
349	15
147	16
790	17
40	18
259	19
134	20
173	21
137	22
466	23

