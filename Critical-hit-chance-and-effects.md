### Critical hit chance

The following factors apply to determining if a hit is a critical hit:

* Base critical hit chance, from Luck, traits (Finesse) and perks (More Critical)
* Add weapon critical chance
* +20 if attacker or target has Jinxed
* Targeted shot: +5 if aiming at legs, +7 for arms, +8 for groin, +10 for head, +30 for eyes, +3 for torso
* +2 if behind target?
* +5 if sneak attack
* If the attacker's skill is greater than 100, then add (skill-100) / 10
* For living targets: add (attacker's Doctor skill - 30) / 15
* For mechanical target's: add (attacker's Science skill - 30) / 15
* +5 if target is prone and attacker is using a weapon with range < 3
* Bonus from to-hit roll: If the chance to hit exceeds the hit-chance roll by more than 10, then divide the difference by 10, round down, and add. Example: if chance to hit is 95%, and hit roll is 47, add (95-47) / 10 = 4 to critical chance.

### Critical effects roll

If a critical hit is made, another roll is performed to determine the severity of the critical hit:

* Start with a random roll from 0 to 99

* Roll a random number between 1 and the difference between critical hit chance and critical hit roll. Example: if critical chance is 10%, and the critical hit roll was 3, then  choose a random value from 1 to (10 - 3 = 7) and add that value to the first roll.

* Multiply the current value by 1.2 if the attacker has the Better Criticals perk (take note that this isn't adding a constant 20 to the roll, so low outcomes are still possible)

* If attacker has the Heavy Handed trait, reduce the roll by a random factor from 0 to the value of the roll. Example: if the above results in a critical effect value of 74, then Heavy Handed results in an actual roll randomly selected between 1 and 74.

### Critical effects tables

Once the critical effect roll is completed, it is used as a lookup into a table of critical hit effects. There are three tables, for ranged, melee, and unarmed attacks.

**Note: There is a major bug in the critical effect determination for melee and unarmed. The code that looks up the appropriate effect, based on severity and aim location, doesn't read the table properly, and may even read into memory beyond the table. This has substantial effects on the probabilities of certain outcomes, the most noticeable of which is a much higher chance for a "torn apart" result (maximum damage multiplier) when using unarmed attack aimed at the left leg, than in any other scenario.**

| Test | test |
| ---  |  --- |
| One. | Two. |

| Aim point | Bypass Defenses | Wicked Hit | Knockdown | Injure | Bit 4 | Bit 5 | Knockout | Break Weapon | "Torn Apart" | Multiple Effects |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | | | |
