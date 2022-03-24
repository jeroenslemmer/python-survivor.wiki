## Wat is python-survivor?

### Survivor is programmeren voor je leven!
Survivor is een python terminal programma dat een arena toont met creatures (wezens) die vechten voor hun leven. Met weapons, armors en healthpacks. Klaar voor de strijd. Hoe slimmer de code van de creature hoe meer kans op overleven. Codeer jouw eigen Creature Hero en win dit gevecht! Survivor is turn based!
#### **Bekijk het filmpje:**
[![Filmpje van de arena](http://img.youtube.com/vi/gs_btWxNzVM/0.jpg)](http://www.youtube.com/watch?v=gs_btWxNzVM)

## Zelf een superieure Creature coderen
Het programma survivor.py gebruikt de **core library** met daarin de base class **Creature**.
Als uitbreiding op de **Creature** class kan jij jouw eigen elite **MyCreature** class maken met allerlei slimmigheden. Je gebruikt daarbij de handige methods uit base **Creature** class en de informatie die je elke keer krijgt uit de omgeving van de arena.

## Welke classes moet je gebruiken?

* Creature class die jij uitbreidt (extend) naar jouw **MyCreature** class
* Arena class voor het registreren van creatures en sources, voor handige info en voor het starten van de battle.
* Item class, waarvan afgeleid: Weapon, Armor en HealthPack waarvan je items kan oppikken in de arena

### Creature class
Een object van deze class is een creature (wezen). Wat kan een creature doen?

* Een creature kan reageren per beurt in de arena (Arena class). In de code van de **act** methode besluit het creature wat te doen:

    * het kan lopen en items: voorwerpen oppikken ten behoeve van aanval, verdediging of gezondheid.

    * het kan nabije voorwerpen en nabije creatures zien en hun positie.

    * het kan andere creatures aanvallen bij een ontmoeting
   
* Een creature toont eigenschappen zoals: positie (x en y), naam (name), aanvalskracht (attack), verdedigingskracht (defense) en gezondheid (health)
   
* Een creature kan van zich zelf nog niet goed besluiten hoe te reageren op nabije voorwerpen en wezens. 
     Deze slimheid moet worden gecodeerd in een uitgebreide (extended) class! Alle slimheid (logica) stop je in de code van de act-methode.

### Arena class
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
### Item class
Items ontstaan op sources in de arena. Ze kunnen een weapon, armor of healthpack zijn. Handig om op te picken en daardoor sterker te worden.

---
## Code
### survivor.py (hoofdprogramma)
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
#### Hoe leid je jouw MyCreature (extended) class af van de core.Creature class
```python
import core
class MyCreature(core.Creature):
# hierna komt jouw slimme code:
    def act(nearCreatures, nearItems):
        self.wander() # nog niet erg slim, maar goed!
```
#### Methodes die je kunt uitbreiden/aanpassen binnen jouw extended class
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
show() moet teruggeven: 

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
self.moveTo((x,y)) # loop in de richting van positie x,y
```
```python
self.moveFrom(object) # loop weg van een object (item of creature)
self.moveFrom((x,y)) # loop weg van positie x,y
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
### Item class 
#### Te lezen Item properties (eigenschappen)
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
```python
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