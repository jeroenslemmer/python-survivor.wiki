## Wat is python-survivor?

### Survivor is programmeren voor je leven!
Survivor is een python terminal programma dat een arena toont met creatures die vechten voor hun leven. Met weapons, armors en healthpacks. Klaar voor de strijd. Hoe slimmer de code van de creature hoe meer kans op overleven. Codeer jouw eigen Creature Hero en win dit gevecht! Survivor is turn based!
#### **Bekijk het filmpje:**
[![Filmpje van de arena](http://img.youtube.com/vi/gs_btWxNzVM/0.jpg)](http://www.youtube.com/watch?v=gs_btWxNzVM)
<a href="http://www.youtube.com/watch?v=gs_btWxNzVM" alt="Filmpje van de arena" target="_blank"><img src="http://img.youtube.com/vi/gs_btWxNzVM/0.jpg"/> </a>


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
     Deze slimheid moet worden gecodeerd in een uitgebreide (extended) class! Alle slimheid (logica) stop je in de code van de act-methode.
```python
import core
class MyCreature(core.Creature):
# hierna komt jouw slimme code:
    def act(nearCreatures, nearItems):
        self.wander() # nog niet erg slim, maar goed!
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
**Deze method MOET je coderen om de creature slimmer te maken**. Het bepaalt hoe de creature reageert met acties zoals lopen of aanvallen. Een creature kan meerdere acties plannen, maar er kan maar één actie worden uitgevoerd per beurt. act() wordt automatisch aangeroepen door de arena aan het begin van elke beurt. 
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
### Te gebruiken Creature properties:
#### name: str --> naam
#### type: type --> type
#### x: int --> x-positie in arena
#### y: int --> y-positie in arena
#### attack: int --> aanvalskracht 
#### defense: int --> verdedigingskracht
#### health: int --> gezondheid, nul of minder betekent het einde!!
## Arena Class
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