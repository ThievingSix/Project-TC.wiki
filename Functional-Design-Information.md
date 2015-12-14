#Game Mechanics
##Core Gameplay
This first-person interactive escape game places the player in the shoes of an inmate on death row. The player experiences the world through the eyes of an inmate with the game taking place in a fully-accessible and interactive prison which is populated by staff, and other inmates. In order to progress in the game, the player must comply with prison life, interacting with inmates, guards, visitors and other prison staff or risk being thrown in the secure housing unit(SHU). The player also has the choice to carefully plot an escape plan, or wait out their inevitable fate. The player has access to resources either through trading, or fashioning them himself, to aid in his escape. They may be subject to random searches, or prison events that may jeopardise a carefully planned escape. 

The game is organised into levels, with each level being set in historical, or futuristic prisons. The universe will contain tidbits of information about the prisoner, and other inmates, as well as historical events and characters. 

##Game Flow

Prisoner starts in a cell > explores cell > finds useful object or is able to talk to another character > player follows prison routine > player is able to search common areas during "free time" > must return to cell during other times > items must be stashed or may be confiscated by guards > prisoner finds enough tools to be able to escape > prisoner escapes.

* Random Searches
* Cover of darkness for exploring "non-accessible" areas.
* Stealth and relationship mechanics with NPC's.

##Characters

* Include historical characters from prisons as both players and NPC's
* Nameless, generic gaurds who serve to simply populate the prison
* Generic guards as well as a guard rank system with unique "wardens"
* Misc NPC's that are involved in prison events(e.g. doctors, counsellors, visitors etc)

##Gameplay Elements

###The Combination System
The game will contain a basic combination system for combining 2 items together, as well as processing items a certain way e.g. filing down. 

The combination system is accessed through the inventory by pressing TAB. Dragging an item on top of another valid item, pulls up a prompt asking the user to confirm the new item. In this way, items can be combined recursively, provided they are valid combinations. e.g. dragging a toothbrush onto a razor blade creates a simple shiv. Dragging a simple shiv onto a wooden handle created a knife. 

Right clicking an item opens a context menu where the user may select the "process" option and a list of relevant processing options will appear. This will depend on the object, e.g. a toothbrush may be sharpened

###Tools/Weapons

This section will contain tools/weapons that the player can physically equip and use

* Screwdriver - A basic tool that can be found around the prison and can be used to pick certain locks, wedge open things and unscrew screws. It may also be used as a weapon that is very effective, but messy. 

* Toothbrush/Toothpaste - A standard issue toothbrush that all inmates get. Comes with toothpaste. May be fashioned into a weapon by sanding down, or combining with other sharp objects. Ineffective weapon on its own. Can be used for oral hygiene, or general cleaning.

* Nail - Item that may be found around the prison. Can be attached to other items, or used in crafting.

* Comb/Hair Brush - A Comb available for purchase from some prison stores, or found around the prison. May be fashioned into a weapon by sanding down, or combining with other sharp objects. Ineffective weapon on its own. Can be used for hair styling.

* Steel Bar - A weapon that can be created by breaking a steel object like a pipe or jail bars. Very deadly weapon, but messy. Can be sharpened. 

* Dirt/Dust/Sand - Environment "blocks" that can be gained from digging or breaking objects. Can be placed to build tunnels etc.

* Guns and Grenades - May include sniper rifle, shotgun, and regular pistol. Very Deadly but exceptionally rare, only found on guards in guard towers, or in the armory. Tear gas and smoke may also be found.

* Ammunition - Most common is rubber bullets, which are non lethal but will stun. Ammunition is locked behind a second door in the armory. 

###Relationships and trading

###Stealth
Guards have a cone of vision, stepping inside the cone of vision triggers their attention. There are three alert levels, and three guard vigilance levels. This section will detail them.

* **Normal** - This vigilance level exists during the day and during times when prisoners are free to roam.
    + Hidden - The guard is unaware of the player.
    + Cautious - The guard has seen the player and will turn towards them, but will not investigate further. Walking into the guards cone of vision triggers this state. If a player commits an offence when the guard is cautious, the guard will react.
    + Alerted - The guard will actively search for the player. Upon finding them they will attack the player if they are hostile, or attempt to restrain the player and take them to the SHU. It is triggered by the player committing an offence
* **Vigilant** - This level exists during the night, or when players are not free to roam, but the prison is not in lockdown.
    + Hidden - The guard is unaware of the player.
    + Cautious - The guard has seen the player and will turn towards them and attempt to investigate. Walking into the guards cone of vision or making a noise triggers this state. If a player commits an offence when the guard is cautious the guard will react. If the guard finds a player while in cautious mode, they will return them to their cell. 
    + Alerted - The guard will actively search for the player. Upon finding them they will attack the player if they are hostile, or attempt to restrain the player and take them to the SHU. It is triggered by the player committing an offence
* **Lockdown** - Activated when the prison is in lockdown.
    + Hidden - The guard is unaware of the player.
    + Alerted - The guard will actively search for the player. Upon finding them they will attack the player if they are hostile, or attempt to restrain the player and take them to the SHU. It is triggered by the player committing an offence or making a noise, or entering the guards cone of vision. 

To avoid detection by a guard, a player uses a combination of stealth mechanics.
* Movement - generates noise, running, more than walking, and walking more than crouching. The most effective way to move is by crouching. However if a guard sees or hears you crouching or running, they will become cautious.
* Light/Dark - moving in the dark makes it more difficult for guards to see you but does not change noise levels. Crouching in the dark makes you invisible to guards, walking in the dark results in guards taking longer to notice you. Running in the dark negates the effects of the darkness.
* Stealth Combat - it will be possible to knock out or kill guards whilst crouching in stealth through a stealth attack mechanic which must be performed whilst the player is in a hidden state, however bodies must be well hidden. If a body is found, the prison will enter lockdown and guards will search the prison until the weapon is found. 

##Game Physics and Statistics

###Movement
Movement is possible through a WASD system. The game will feature a look around corners mode by pressing Q or E. Jump will be possible through SPACEBAR, whilst crouch will be implemented with CTRL. To run the player will hold SHIFT and to walk they will release SHIFT. The player can move the camera using the mouse. 
###Collision
The game will feature real world physics. Falling from large heights will result in death. Objects will be able to be picked up and moved, provided they are not heavier than an average person could lift. All walls and objects will have a collider. 
###Combat
The game will feature a combat system. This is implemented in two main ways, through shooting projectiles(guns) or through melee combat. 
* Melee Combat - will occur with melee weapons and over a short range. This will be the most common method of combat, however the game will actively discourage open combat, and guards will be difficult to overpower without stealth attacks. 
* Guns - if a player obtains a gun of any kind, and if they fire it, all guards will be alerted and the prison will enter lockdown. Guns should only be used in extreme circumstances. 

##Artificial Intelligence

Will be divided into two streams, Fixed and Random.
* Fixed - Some guards will have fixed positions or fixed patrol routes and will not deviate from them unless alerted.
* Random - Some guards will perform random patrols of areas of the prison, if they find anything out of place, the prison will enter lockdown and prisoners will be searched. 

##Multiplayer
This game will be single player only

##User Interface
The user interface will be minimalistic, and the player can only hold 3 objects at a time. Any other objects must be stashed in storage areas. Picking up objects will be performed by holding the F key. Throwing objects will be performed by clicking mouse1. Clicking will also be used to attack or perform the function of the tool the user currently has equipped.
##Flow Chart
##Functional Requirements
##Mockups
##GUI Objects