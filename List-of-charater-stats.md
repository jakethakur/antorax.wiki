## Character stats table

| Javascript | What it does |
| --- | --- |
| damage: x | Changes damage dealt from an attack. Can interact with some spells and abilities to decide how strong they are. |
| maxHealth: x | Changes character maximum health. Generally 50 is the level 1 maximum health, and this increases by 5 for every level. Try to keep this consistent with the character's level. |
| defence: x | Reduces damage taken. 1 defence = 0.1 less damage taken. |
| criticalChance: x | Changes chance of dealing double damage with an attack. Percentage value - maximum 100. |
| dodgeChance: x | Changes chance of ignoring an enemy attack. Percentage value - maximum 100. |
| flaming: x | x = tier of flaming (displayed ingame as roman numerals). Makes the attacks flaming, meaning 1 damage is dealt every second for 3 seconds for tier 1 and is more powerful at higher tiers  (exact stats tbc). On attack, this status is refreshed (cannot stack). Ignores defence. |
| focusSpeed: x | **Player archer only**. Increases the speed that the archer can focus their shots. |
| healthRegen: x | Changes rate of health regeneration (in health per second). |
| looting: x | **Player only**. Changes chance of recieving any item (e.g: junk item, unidentified item, gold, quest item) from a corpse. Percentage value - maximum 100. |
| poisonX: x | Deals bonus damage to the enemy (poisonX) over a time period (poisonY). This ability can stack. Ignores defence. |
| poisonY: x | See poisonX above. |
| reflection: x | Changes the amount of damage dealt back to enemies when the character is attacked, as a percentage of the damage that they deal to the character. Doesn't reflect status effects. Percentage value - maximum 100. |
| stun: "+xs" | Sets the amount of time that the character stuns an enemy for after it attacks. When stunned, an enemy cannot move, attack, cast or channel. The enemy continues to regen. |
| swimSpeed: "+x/s" | Changes character's movement speed **in water (and mud)**. Measured in pixels per second (one tile = 60 pixels). Often 1/3 of walkSpeed. | 60/s |
| walkSpeed: "+x/s" | Changes character's movement speed **on land**. Measured in pixels per second (one tile = 60 pixels). | 180/s |  |