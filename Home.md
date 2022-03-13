## Wat is python-survivor?

### Survivor is programmeren voor je leven!
Survivor is een python terminal programma dat een arena toont met creatures die vechten voor hun leven. Met weapons, armors en healthpacks. Klaar voor de strijd. Hoe slimmer de code van de creature hoe meer kans op overleven. Codeer jouw eigen Creature Hero en win dit gevecht! Survivor is turn based!
#### **Bekijk het filmpje:**
[![Filmpje van de arena](http://img.youtube.com/vi/gs_btWxNzVM/0.jpg)](http://www.youtube.com/watch?v=gs_btWxNzVM)

## Zelf een Creature coderen
Het programma survivor.py gebruikt de **core library** met daarin de base class **Creature**.
Als uitbreiding op de **Creature** class kan jij jouw eigen elite **MyCreature** class maken met allerlei slimmigheden. Je gebruikt daarbij de handige methods uit base **Creature** class en de informatie die je elke keer krijgt uit de omgeving van de arena.
## Hoe maak je een creature van jouw class in survivor.py?
```python
from MyCreature import MyCreature

arena = core.Arena(15,15)
arena.registerCreature(MyCreature(name='Hero', character='P'))
```

## Wat is de Creature class?
Een object van deze class is een creature: een wezen. Wat kan een wezen doen?

* Het kan reageren per beurt in de arena (Arena class). In de code van de **act** methode besluit het wezen wat te doen:

    * het kan lopen en items: voorwerpen oppikken ten behoeve van aanval, verdediging of gezondheid.

    * het kan nabije voorwerpen en nabije wezens zien en hun positie.

    * het kan andere wezens aanvallen bij een ontmoeting
   
* Het toont eigenschappen zoals: positie (x en y), naam (name), aanvalskracht (attack), verdedigingskracht (defense) en gezondheid (health)
   
* Het kan niet goed besluiten hoe te reageren op nabije voorwerpen en wezens. 
     Deze slimheid moet worden gecodeerd in een uitgebreide (extended) class! Alle slimheid stop je in de act-methode. 

## methodes die je kan gebruiken vanuit jouw extended class
  
### __init__(type: str, name: str, color: str, character: str)
bepaalt de eigenschappen bij het maken van een Creature object
#### Code voorbeeld
```python
hero = MyCreature('knight','Ivanhoe','white','I')
```
### act(nearCreatures, nearItems) 
**Deze method MOET je coderen om de creature slimmer te maken**. Het bepaalt hoe de creature reageert met lopen of aanvallen. Een creature kan meerdere acties plannen, maar er kan maar een actie worden uitgevoerd per beurt.
#### Parameters:

* nearCreatures: de lijst van nabije creatures, gesorteerd op afstand.

* nearItems: de lijst van nabije items, gesorteerd op afstand.

#### Code voorbeeld:
```python
    def act(self, nearCreatures, nearItems):
      if len(nearCreatures) > 0 and self.attack > 0 and \
        nearCreatures[0].x == self.x and nearCreatures[0].y == self.y:
        self.hit(nearCreatures[0])
      else:
        self.wander()
```
#### Aanroep
act() wordt automatisch aangeroepen door de arena aan het begin van elke beurt. 

### moveRight()
Beweeg de creature naar rechts in de arena, pik eventuele items op.
#### Code voorbeeld (vanuit de methode act)
```python 
self.moveRight()
```
### moveLeft()
Beweeg de creature naar links in de arena, pik eventuele items op.
#### Code voorbeeld (vanuit de methode act)
```python 
self.moveLeft()
```
### moveDown()
Beweeg de creature naar beneden in de arena, pik eventuele items op.
#### Code voorbeeld (vanuit de methode act)
```python 
self.moveDown()
```
### moveUp()
Beweeg de creature naar rechts in de arena, pik eventuele items op.
#### Code voorbeeld (vanuit de methode act)
```python 
self.moveUp()
```
     moves the creature to the left in the arena, picking up items

   moveUp()
     moves the creature to the top in the arena, picking up items
 
   moveDown()
     moves the creature to the bottom in the arena, picking up items

   hit(enemy: Creature)
     lets the creature hit an enemy (opponent) at the same position. Damage depends
     on the attack of the creature and on the defense of the opponent.
   
   wait()
     do nothing and see what happens

   wander()
     move in a random direction

   moveTo(object)
     calculates a direction towards an object and moves accordingly

   moveFrom(object)
     calculates a direction away from an object and moves accordingly

   hasPlan()
     returns true if actions are already planned

   clearPlan()
     removes all planned actions

   show() <to be changed in extended class>
     returns:
       - the character of the creature that is displayed at its position in the arena
       - the color of the creature that is displayed at its position in the arena

   __str__() <to be changed in extended class>
      returns the string of the object

