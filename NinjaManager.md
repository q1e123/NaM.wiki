# NinjaManager
`pipenv run python ninjamanager.py <OPTIONS>`

## Current options:
* -h : firefox will run in headless mode (you won't see it)
* -r : routine, must be proceeded by a file that contains a list of accounts and their routines (it's made for bots as it uses tor)
* -ca: create accounts, must be proceeded by an ammount and a file in which emails and passwords will be stored
* -f: routine for mains, must be proceeded by a file that contains a list of accounts and their routines  (uses normal firefox)

### Using routines
The account list must be in the next format
username_or_email password first_action;second_action;...

Actions:
* AF - Attack friends
* AR - Attack random

***

* FGF - Farm gold frozen island
* FGD - Farm gold deadshore
* FGT - Farm gold tsunade
* FGP - Farm gold panda

***

* Dice - Farm dice
* Ink - Farm Ink
* Web - Farm Web
* Wood - Farm Wood
* IronS- Farm Iron Snow Country
* Dark_chakra_eel - Farm Dark Chakra Eel
* Granite - Farm Granite
* Serpent_scale - Farm Serpent Scale
* Serpent_soul - Farm Serpent Soul 
* Lava - Farm Lava
* Quicklime - Farm Quicklime
* Uchiha_crest - Farm Uchiha crest - easy path
* Cursed_feather - Farm Cursed feather

***

* zabuza - Attack ToG Zabuza
* zabuza2 - Attack ToG Zabuza for LW
* Jinin - Attack ToG Jinin
* Jinin2- Attack ToG Jinin for LW
* Jinpachi - Attack ToG Jinpachi
* Ameyuri - Attack ToG Ameyuri
* Kushimaru - Attack ToG Kushimaru
* Kushimaru2 - Attack ToG Kushimaru for LW
* Fuguki - Attack ToG Fuguki
* Mangestu - Attack ToG Mangestu

***

* Demonic_flute - Farms demonic flute LW
* Firestorm_staff - Farms Firestorm staff LW
* Occult_grimoire - Farms Occult grimoire LW

***

* Recipe - Get the daily recipe
* WheelM - Get the material from daily wheel
* WheelG - Get gold from daily wheel

***

* Snow - Does all missions in Snow Country
* Frozen - Does all missions in Frozen Island
* Friends - Adds friends from nm_friends file
* Intro - Does the all the stuff until Forest (Snow, Frozen, Friends, the intro missions) **intended for new bots**

***


**AR, Farm and ToG actions will take place until energy is depleted**

**Progress actions will stop if mission failed so it's best used on beginner**

#### Example:
user pass AF;AR;FGF

