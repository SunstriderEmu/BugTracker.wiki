Sunstrider has a custom non blizz Duel Zone we can use, here's the principle :

* A duel zone is like a sanctuary, horde/alliance players can't fight themselves, except with duels.
* When starting a duel, the players cooldown are reset (only for arena-usable spells).
* When ending a duel, the players life and mana are replenished. (as well as those of their pets ?)
* When duelling, you can only see the opposite players and pets, every other units disappears.
* Most consumables aren't consumed in bags when used in duel zone.
* A player can't be in PvP mode in duel area.

The duel zone is delimited with the npc 91535 which apply an aura to every players around himself, with a 100m radius. The aura applied (53086) is an aura of custom type SPELL_AURA_APPLY_EXTRA_FLAG, and applies the PLAYER_EXTRA_DUEL_AREA on self. 

The duel zone npc can also be used as a portable sanctuary zone.
