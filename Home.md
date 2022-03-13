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

* Het kan reageren per beurt in de arena (Arena class).

    * het kan lopen en voorwerpen oppikken ten behoeve van aanval, verdediging of gezondheid.

    * het kan nabije voorwerpen en nabije wezens zien en hun positie.

    * het kan andere wezens aanvallen bij een ontmoeting
   
* Het toont eigenschappen zoals: positie (x en y), naam (name), aanvalskracht (attack), verdedigingskracht (defense) en gezondheid (health)
   
* Het kan niet goed besluiten hoe te reageren op nabije voorwerpen en wezens. 
     Deze slimheid moet nog worden gecodeerd in een uitgebreide (extended) class!

