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
self.name #naam
self.type type # type
self.x # x-positie in arena
self.y # y-positie in arena
self.attack # aanvalskracht 
self.defense # verdedigingskracht
self.health # gezondheid, nul of minder betekent dood!!
```
### Item Class (Weapon, Armor, HealthPack)
#### Te lezen Creature properties (eigenschappen)
```python
item.type # ItemType.WEAPON of ItemType.ARMOR of ItemType.HEALTHPACK
item.x # x-positie in arena
item.y # y-positie in arena
```
### Arena Class
Een object van deze class

* is een gesloten en onveranderlijk slagveld voor creatures (wezens), sources (bronnen) en items (voorwerpen)
* kan registreren:
    * creatures (Creature class)
    * sources van items van een bepaald type
* laat alle creatures per beurt iets doen
* laat alle sources per beurt een item maken (met een bepaalde kans)
* toont de volgende informatie:

    * het slagveld met creatures en items
    * een log of laatste gebeurtenissen
    * een overzicht van de status van de creatures
## methodes die je kan gebruiken vanuit jouw extended class
### `__init__`(width: int, height: int) 
Bepaalt de afmetingen van het slagveld bij creatie.

### registerCreature(creature: Creature):
Registreer een creature en plaatst het random in het slagveld
#### Code voorbeeld
```python
    arena.registerCreature(hero)
```
### registerSource(itemClass, chance: float)
Registreer een source en plaats het random verspreid in het slagveld.
#### Parameters
* itemClass -> core.HealthPack, core.Weapon of core.Armor
* chance -> kans op een nieuw item
#### Code voorbeeld
```python
    arena.registerSource(core.Weapon, 0.02)
```
### start()
start het gevecht en het toont de situatie
#### Code voorbeeld
```python
    arena.start()
```
### Te gebruiken Arena properties:
#### width: int --> breedte (horizontaal) van het slagveld
#### height: int --> hoogte (verticaal) van het slagveld
#### pause: Bool --> moet het proces bij elke beurt worden gepauzeerd voor debugging?