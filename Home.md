## Wat is python-survivor?

### Survivor is programmeren voor je leven!
Survivor is een python terminal programma dat een arena toont met creatures die vechten voor hun leven. Met weapons, armors en healthpacks. Klaar voor de strijd. Hoe slimmer de code van de creature hoe meer kans op overleven. Codeer jouw eigen Creature Hero en win dit gevecht! Survivor is turn based!
#### **Bekijk het filmpje:**
[![Filmpje van de arena](http://img.youtube.com/vi/gs_btWxNzVM/0.jpg)](http://www.youtube.com/watch?v=gs_btWxNzVM)

## Zelf een superieure Creature coderen
Het programma survivor.py gebruikt de **core library** met daarin de base class **Creature**.
Als uitbreiding op de **Creature** class kan jij jouw eigen elite **MyCreature** class maken met allerlei slimmigheden. Je gebruikt daarbij de handige methods uit base **Creature** class en de informatie die je elke keer krijgt uit de omgeving van de arena.

### Hoe maak je een creature van jouw class in survivor.py?
```python
from MyCreature import MyCreature

hero = MyCreature(name='Hero', character='P')

```
### Hoe registreer je jouw creature in de arena?
```python
import core

arena = core.Arena(15,15)
arena.registerCreature(hero)
```

## Welke classes moet je gebruiken?

* Creature class die jij extendt naar jouw **MyCreature** class
* Arena class voor het registreren van creatures en sources, voor handige info en voor het starten van de battle.

## Creature class
Een object van deze class is een creature: een wezen. Wat kan een wezen doen?

* Een wezen kan reageren per beurt in de arena (Arena class). In de code van de **act** methode besluit het wezen wat te doen:

    * het kan lopen en items: voorwerpen oppikken ten behoeve van aanval, verdediging of gezondheid.

    * het kan nabije voorwerpen en nabije wezens zien en hun positie.

    * het kan andere wezens aanvallen bij een ontmoeting
   
* Een wezen toont eigenschappen zoals: positie (x en y), naam (name), aanvalskracht (attack), verdedigingskracht (defense) en gezondheid (health)
   
* Een wezen kan niet goed besluiten hoe te reageren op nabije voorwerpen en wezens. 
     Deze slimheid moet worden gecodeerd in een uitgebreide (extended) class! Alle slimheid stop je in de act-methode.
```python
import core
class MyCreature(core.Creature):
# hierna komt jouw slimme code:
    def act(nearCreatures, nearItems):
```
enzovoort...
## methodes die je kan gebruiken vanuit jouw extended class

### `__init__`(type: str, name: str, color: str, character: str)
Bepaalt de eigenschappen bij het maken van een Creature object
#### Code voorbeeld
```python
hero = MyCreature('knight','Ivanhoe','white','I')
```
### act(nearCreatures, nearItems) 
**Deze method MOET je coderen om de creature slimmer te maken**. Het bepaalt hoe de creature reageert met acties zoals lopen of aanvallen. Een creature kan meerdere acties plannen, maar er kan maar één actie worden uitgevoerd per beurt.
#### Parameters:

* nearCreatures: de lijst van nabije creatures, gesorteerd op afstand.

* nearItems: de lijst van nabije items, gesorteerd op afstand.

#### Code voorbeeld:
```python
    def act(self, nearCreatures, nearItems):
      if len(nearCreatures) > 0 and self.attack > 0 and nearCreatures[0].x == self.x and nearCreatures[0].y == self.y:
        self.hit(nearCreatures[0])
      else:
        self.wander()
```
#### Aanroep
act() wordt automatisch aangeroepen door de arena aan het begin van elke beurt. 

### moveRight()
Beweeg de creature naar rechts in de arena, pik eventuele items op.
#### Code voorbeeld
```python 
self.moveRight()
```
### moveLeft()
Beweeg de creature naar links in de arena, pik eventuele items op.
#### Code voorbeeld
```python 
self.moveLeft()
```
### moveDown()
Beweeg de creature naar beneden in de arena, pik eventuele items op.
#### Code voorbeeld
```python 
self.moveDown()
```
### moveUp()
Beweeg de creature naar rechts in de arena, pik eventuele items op.
#### Code voorbeeld
```python 
self.moveUp()
```
### hit(enemy: Creature)
Val een enemy aan als hij op dezelfde positie is als de creature. De schade hangt af van de attack van de creature en defense van de enemy.
#### Code voorbeeld
```python
enemy = nearCreatures[x]
self.hit(enemy)
```
### wait()
Doe niets en wacht af.
#### Code voorbeeld
```python
self.wait()
```
### wander()
Loop in een willekeurige richting
#### Code voorbeeld
```python
self.wander()
```
### moveTo(object)
Loop in de richting van een object (item of creature)
#### Code voorbeeld
```python
object = nearbyItems[x]
self.moveTo(object)
```
### moveFrom(object)
Loop weg van een object (item of creature)
#### Code voorbeeld
```python
object = nearbyCreature[x]
self.moveFrom(object)
```
### hasPlan()
Vraag of er nog acties zijn gepland. hasPlan() geeft true terug (return True) als er acties gepland staan.
#### Code voorbeeld
```python
if self.hasPlan():
    self.wait()
```
### clearPlan()
Verwijder alle geplande acties.
#### Code voorbeeld
```python
if self.hasPlan():
    self.clearPlan()
```
### show() 
Geeft het character (symbool of letter) en de kleur terug van de creature zoals te tonen in de arena
Moet teruggeven: 

* het character van de creature dat wordt getoond op zijn positie in de arena
* the kleur van de creature dat wordt getoond op zijn positie in de arena
#### Code voorbeeld
```python
def show(self):
    if self.health < 4:
        return 'R', 'red'
```
### `__str__`() 
Geeft de string terug die het object van de creature beschrijft
#### Code voorbeeld
```python
def str(self):
    return 'Sire ' + self.name + ' the Magnificant' 
```
## Arena Class
Een object van deze class

* is a closed playing field for creatures, sources and items

    * can register and position:
    * creatures (Creature class)
    * sources (Source class) of items (Item Class) of certain types (ItemType class)
#   
#   - lets all creatures act turn based
#
#   - lets all sources act turn based to spawn new items
#  
#   - lets display:
#       . the playing field with creatures and items
#       . a log of the latest events
#       . a overview of the status of the creatures
#
# ######## methods for public use:
#
#   __init__(width: int, height: int) 
#     determines the dimensions at creation
#
#   registerCreature(creature: Creature):
#     registers and positions a given creature
#     
#   registerSource(itemClass, chance: float)
#     creates, registers and positions a source of given itemclass, with a given 
#     chance of spawning a new item.
#
#   start()
#     starts the play and display
# 
# ######## properties for public use:
#
#   width: int (width, horizontally of playing field of arena)
#   height: int (height, vertically of playing field of arena)
#   pause: Bool (should there be paused every turn of not)