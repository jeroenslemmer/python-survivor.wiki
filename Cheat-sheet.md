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
### Creature
#### Hoe leid je mijn MyCreature (extended) class af van de core.Creature class
```python
import core
class MyCreature(core.Creature):
# hierna komt jouw slimme code:
    def act(nearCreatures, nearItems):
        self.wander() # nog niet erg slim, maar goed!
```
#### methodes die je kan uitbreiden/aanpassen binnen jouw extended class
```python
def __init__(self, type: str, name: str, color: str, character: str): # zet eigenschappen van Creature 
```
```python
def act(self, nearCreatures, nearItems): # deze methode uitbreiden om jouw creature slimmer te laten reageren
```
**Parameters:**

* nearCreatures: de lijst van nabije creatures, gesorteerd op afstand.
* nearItems: de lijst van nabije items, gesorteerd op afstand.

##### Code voorbeeld:
```python
    def act(self, nearCreatures, nearItems):
      if len(nearCreatures) > 0 and self.attack > 0 and \ 
        nearCreatures[0].x == self.x and nearCreatures[0].y == self.y:
        self.hit(nearCreatures[0])
      else:
        self.wander()
```
```python
def show(self): # geef het character en de kleur terug van de creature in arena
Moet teruggeven: 

* het character van de creature dat wordt getoond op zijn positie in de arena
* de kleur van de creature dat wordt getoond op zijn positie in de arena
#### Code voorbeeld
```python
def show(self):
    if self.health < 4:
        return 'R', 'red'
```
```python
def __str__(self) # geef beschrijving van de creature terug (string)
```
#### Code voorbeeld
```python
def __str__(self): 
    return 'Sire ' + self.name + ' the Magnificant' 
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
### Item Class (Weapon, Armor, HealthPack)
#### Te lezen Creature properties (eigenschappen)
```python
item.type # ItemType.WEAPON of ItemType.ARMOR of ItemType.HEALTHPACK
item.x # x-positie in arena
item.y # y-positie in arena
```
### Arena Class
#### methodes die je kan uitbreiden/aanpassen vanuit jouw extended class
```python
def __init__(self, width: int, height: int):  # bepaalt de afmetingen van het slagveld bij creatie.

### registerCreature(creature: Creature):
Registreer een creature en plaatst het random in het slagveld
#### Code voorbeeld
```python
arena.registerCreature(hero) # registreer een creature en plaats het random in het slagveld
```
```python
arena.registerSource(itemClass, chance: float) # registreer een source en plaats het random verspreid in het slagveld
```
#### Parameters

* itemClass -> core.HealthPack, core.Weapon of core.Armor
* chance -> kans op een nieuw item
```python
arena.start() # start het gevecht en het toont de situatie
```
### Te lezen Arena properties (eigenschappen):
```python
arena.width # breedte (horizontaal) van het slagveld
arena.height # hoogte (verticaal) van het slagveld
arena.pause # Bool --> moet het proces bij elke beurt worden gepauzeerd voor debugging?
```