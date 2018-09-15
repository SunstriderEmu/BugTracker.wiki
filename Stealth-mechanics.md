Sunstrider has custom fully reworked spell stealth mechanics.

This source was largely used : [http://wolfendonkane.pagesperso-orange.fr/furtivite.html here] (Beware, french)

Related topic [[Stealth detection warning]].

== Involved aura types ==
* '''SPELL_AURA_MOD_STEALTH'''
: Modify the distance at which the owner is detected. This is use in conjunction with the caster level, the visibility is affected as follow :
: visibleDistance += casterLevel - GetTotalAuraModifier(SPELL_AURA_MOD_STEALTH)/5.0f
: Max level stealth spell have 350 as modifier, so if you're level 70, this visible distance is not changed (70 - 350/5 = 0).
: This is probably made so that if you're using a low level stealth spell, you're more easily detectable.
* '''SPELL_AURA_MOD_STEALTH_LEVEL'''
: Modify the distance at which the owner is detected, 1 yard per modifier. For example the rogue talent "Master of illusions" brings 3 modifiers per point in the talent. Items improving stealth also use this aura type.
* '''SPELL_AURA_MOD_DETECT'''
: Modify the detection range of the owner. We've set 0.5y per modifier for now. Spells like "Track Hidden" have 30 (15y).
* '''SPELL_AURA_MOD_DETECTED_RANGE'''
: Modify the range at which the aura owner is detected. This is only used by spells 32926 and 41233, and is not implemented.

== Visibility distance calculation ==
'''visibleDistance'''  = The distance we can see a target, in yards.

1. '''visibleDistance''' = 17.5f; 
: Base visibility distance
2. '''visibleDistance''' += casterLevel - GetTotalAuraModifier(SPELL_AURA_MOD_STEALTH)/5.0f
: Will almost always do visibleDistance += 0
3. '''visibleDistance''' -= target->GetTotalAuraModifier(SPELL_AURA_MOD_STEALTH_LEVEL)
: Substract distance from talents and items of targets
4. '''visibleDistance''' += GetTotalAuraModifierByMiscValue(SPELL_AURA_MOD_DETECT, 0) /2.0f
: Add distance from own detection auras
5. Cap '''visibleDistance''' at 45f max and 2.5f min.
:
6. Multiply resulting distance according to this graph:

[[File:stealthdisk.png|border|500px]]
(front : normal distance, back : can't see)

7. Done
:



Some value may need tweaking, especially the base distance and the divisor on SPELL_AURA_MOD_DETECT.

Notes :
* Vanish has a dummy spell (18461) preventing units from being seen for 2.5s.
* In every other case, you can always see stealth units colliding with you (distance = 0).
