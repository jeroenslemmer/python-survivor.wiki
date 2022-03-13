## What is the Creature class?
An object of this class is a creature. What can a creature do?

* It can act (turn-based) in an arena (Arena class).

    * it can walk and pick up items to provide it with attack, defense and health

    * it can see nearby items and nearby creatures and there position

    * it can hit other creatures at its position
   
* It exposes certain properties as: position (x,y), name, attack, defense and health
   
* It can not make good decisions on how to react to nearby items and nearbycreatures. 
     This intelligence has to be added in an extended class

