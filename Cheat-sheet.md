#### Hoe maak je een creature van jouw class in survivor.py?
```python
from MyCreature import MyCreature
hero = MyCreature(name='Hero', character='P')
```
#### Hoe registreer je jouw creature in de arena?
```python
import core
arena = core.Arena(15,15)
arena.registerCreature(hero)
```
### Creature class
#### Hoe leid je mijn MyCreature (extended) class af van de core.Creature class
```python
import core
class MyCreature(core.Creature):
# hierna komt jouw slimme code:
    def act(nearCreatures, nearItems):
        self.wander() # nog niet erg slim, maar goed!
```
#### methodes die je kunt uitbreiden/aanpassen binnen jouw extended class
```python
def __init__(self, type: str, name: str, color: str, character: str): # zet eigenschappen van Creature 
```
```python
def act(self, nearCreatures, nearItems): # deze methode uitbreiden om jouw creature slimmer te laten reageren
```
parameters:

* nearCreatures: de lijst van nabije creatures, gesorteerd op afstand.
* nearItems: de lijst van nabije items, gesorteerd op afstand.
voorbeeld:
```python
def act(self, nearCreatures, nearItems):
  if len(nearCreatures) > 0 and self.attack > 0 and \ 
    nearCreatures[0].x == self.x and nearCreatures[0].y == self.y:
    self.hit(nearCreatures[0])
  else:
    self.wander()
```
```python
def __str__(self) # geef beschrijving van de creature terug (string)
```
voorbeeld:
```python
def __str__(self): 
    return 'Sire ' + self.name + ' the Magnificant' 
```
```python
def show(self): # geef het character en de kleur terug van de creature in arena
```
moet teruggeven: 

* het character van de creature dat wordt getoond op zijn positie in de arena
* de kleur van de creature dat wordt getoond op zijn positie in de arena
voorbeeld:
```python
def show(self):
    if self.health < 4:
        return 'R', 'red'
```
#### Methodes vanuit de act() methode aan te roepen:
```python
self.moveRight() # beweeg de creature naar rechts in de arena, pik eventuele items op.
```
```python
self.moveLeft() # beweeg de creature naar links in de arena, pik eventuele items op.
```
```python
self.moveDown() # beweeg de creature naar beneden in de arena, pik eventuele items op.
```
```python
self.moveUp() # beweeg de creature naar omhoog in de arena, pik eventuele items op.
```
```python
self.hit(enemy) val een enemy aan als hij op dezelfde positie is als de creature.
```
```python
self.wait() # doe niets en wacht af.
```
```python
self.wander() # loop in een willekeurige richting
```
```python
self.moveTo(object) # loop in de richting van een object (item of creature)
```
```python
self.moveFrom(object) # loop weg van een object (item of creature)
```
```python
self.hasPlan() # vraag of er nog acties zijn gepland. geeft true als nog acties gepland.
```
```python
self.clearPlan() # verwijder alle geplande acties.
```
#### Te lezen Creature properties (eigenschappen)
```python
creature.name #naam
creature.type type # type
creature.x # x-positie in arena
creature.y # y-positie in arena
creature.attack # aanvalskracht 
creature.defense # verdedigingskracht
creature.health # gezondheid, nul of minder betekent dood!!
```
### Item class (Weapon, Armor, HealthPack)
#### Te lezen Creature properties (eigenschappen)
```python
item.type # ItemType.WEAPON of ItemType.ARMOR of ItemType.HEALTHPACK
item.x # x-positie in arena
item.y # y-positie in arena
```
### Arena class
#### methodes die je kunt gebruiken:
```python
arena = Arena(30,30) # maak een arena met breedte en hoogte van het slagveld
```
arena.registerCreature(creature) # registreer een creature en plaatst het random in het slagveld
```
```python
arena.registerSource(HealthPack,0.05) # registreer een source en plaats het random verspreid in het slagveld
```
parameters:

* itemClass: core.HealthPack, core.Weapon of core.Armor
* chance: kans op een nieuw item
```python
arena.start() # start het gevecht en toon de situatie
```
#### Te lezen Arena properties (eigenschappen):
```python
arena.width # breedte (horizontaal) van het slagveld
arena.height # hoogte (verticaal) van het slagveld
arena.pause # Bool --> moet het proces bij elke beurt worden gepauzeerd voor debugging?
```