# Implementation tasks
Tasks ready to code for next release:
* (Done) Hook for triggers which change mission or campaign variables
* (Done) Additional Actor data available from Lua: Position, player/team, player's main character and squadmates, race/gender/age
* Hooks in combat evaluations: to-hit chance, damage, critical chance and effects
* (Done) Make date/time calculations customizable - allows for changing start date, as well as possibility of custom calendars (months/days)
* (Done) Add command-line option to select configuration file to use (useful with multiple mods installed)
* (Done) Add config-file option to specify Lua script file name

Tasks for 0.40:
* Bug fixes: Critical effect bugs on disarm and effect table lookup, damage calculation of Bonus H2H damage/attack

# Research tasks
* Class member layout for other entity types: Weapon, Armor, Consumable, Inventory

* Look into other existing bugged perks/traits (Night Person, Ghost, Drunk status)

* Vehicle crouch/prone bug

* Burst bug - check and confirm behaviors and current hex patch

* Random encounters crash

* Look into other vehicle bugs - using wrong sounds for weapons, and driver skills rather than Gunner

* Check and eliminate any hardcoded limit on vehicle passengers

* Are custom races possible? Find how many locations use # of race types - only known so far is kill lists, and the constructor could be modified to increase the limit

# Long-term items

* Remove limit on number of squad members, and research possibility of adding scroll buttons (or a bar?) to squad list displays

* Scriptable dialog interactions (prerequisite research: triggers/actions, dialog start hook point, UI control customization, mouse click on controls)


