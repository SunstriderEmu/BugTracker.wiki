# Added

New functions added for sunstrider.

## Events
  - **SMART\_EVENT\_FRIENDLY\_KILLED = 100**
      - Arguments:
          - maxRange
          - entry (0 for any)
          - guid (0 for any)
      
      - Description : Triggers when a friendly creatures dies *at most 60y away*.
      - Note: You can get the killed creature with the target SMART\_TARGET\_ACTION\_INVOKER
  - **EVENT\_VICTIM\_NOT\_IN\_LOS = 101**
      - Arguments:
          - repeat time,
          - invert (triggers if target IS in LoS)
      - Description: Triggers when current victim is not in Los, checked every <repeat time>.
  - **SMART\_EVENT\_ATTACKED\_UNIT\_DIED = 102**
      - Arguments: none
      - Description: Triggers when attacked unit dies (not necessarily killed by creature).
  - **SMART\_EVENT\_ENTER\_PHASE = 103**
      - Arguments:
          - phase
      - Description: Triggers when SmartAI phase changes to given phase.
  - **SMART\_EVENT\_GO\_LOOT_STATE\_CHANGED = 104**
      - Arguments:
          - stateMask (LootState)
      - Description: 
  - **SMART\_EVENT\_AFFECTED\_BY\_MECHANIC = 105**
      - Arguments:
          - checkTimer
          - mechanicMask
      - Description: 
  - **SMART\_EVENT\_EVENT\_TEMPLATE\_PHASE\_CHANGE = 106**
      - Arguments:
          - event phase mask (<= SMART_EVENT_PHASE_ALL)
      - Description: INTERNAL USE ONLY
  - **SMART\_EVENT\_ON\_MELEE\_PROC\_HIT = 107**
      - Arguments: 
        - hitMask (see ProcFlagsHit)
      - Description: Called when a target was hit in melee.

## Actions

  - **SMART\_ACTION\_SET\_UNIT\_FIELD\_BYTES\_2 = 150**
  - **SMART\_ACTION\_REMOVE\_UNIT\_FIELD\_BYTES\_2 = 151**
      - *same as SMART\_ACTION\_REMOVE\_UNIT\_FIELD\_BYTES\_1 but for
        UNIT\_FIELD\_BYTES\_2 instead of UNIT\_FIELD\_BYTES\_1.*
  - **SMART\_ACTION\_LOAD\_PATH = 152**
      - Arguments:
          - pathId
      - Description : Load the given waypoint path on the targets.
  - **SMART\_ACTION\_TELEPORT\_ON\_ME = 153**
      - Arguments:
          - useVisual
      - Description: Teleport **THE TARGETS** on the creature.
  - **SMART\_ACTION\_SELF\_TELEPORT\_ON\_TARGET = 154**
      - Arguments:
          - useVisual
      - Description: Teleport the creature on the target (on the first found if multiple targets given).
  - **SMART\_ACTION\_ASSIST = 155**
      - Arguments: none
      - Description: Attack start on target's victim, if any.
  - **SMART\_ACTION\_PREVENT\_MOVE\_HOME = 156**
      - Arguments:
          - prevent: (0/1) Enable prevent.
      - Description: Prevent creature moving home or resuming waypoints on evade.
  - **SMART\_ACTION\_ADD\_TO\_FORMATION = 157**
      - Arguments: none
      - Description: Add target(s) to own formation with leader as self
    //affected creature add target(s) to own formation
  - **SMART\_ACTION\_REMOVE\_FROM\_FORMATION = 158** 
      - Arguments: none
      - Description: Remove target(s) from own formation (with leader as self)
  - **SMART\_ACTION\_BREAK\_FORMATION = 159** 
      - Arguments: none
      - Description: Empty and remove the formation with this creature as a leader.
  - **SMART\_ACTION\_SET\_MECHANIC\_IMMUNITY = 160**
      - Arguments:
          - type: MechanicMask
          - apply: true/false
      - Description:
  - **SMART\_ACTION\_SET\_SPELL\_IMMUNITY = 161**
      - Arguments:
          - type: SpellId
          - apply: true/false
      - Description:
  - **SMART\_ACTION\_SET\_EVENT\_TEMPLATE\_PHASE = 162** 
      - Arguments:
          - Phase: 
      - Description: INTERNAL, DO NOT USE.
    // 
  - **SMART\_ACTION\_STORE\_PHASE = 163**
      - Arguments: none
      - Description: Store a phase for future usage
  - **SMART\_ACTION\_RESTORE\_PHASE = 164**
      - Arguments: none
      - Description: Apply last phase stored  by SMART\_ACTION\_STORE\_PHASE

## Targets

  - **SMART\_TARGET\_PLAYER\_CASTING\_DISTANCE = 101**
      - Arguments:
          - maxDist
      - Description : Any players being currently casting at max given
        distance.
  - **SMART\_TARGET\_FRIENDLY\_HEALTH\_PCT = 102**
      - Arguments:
          - maxDist
          - percentBelow
          - entry: 0 = any
      - Description : Any friendly units at given distance below percentBelow HP%. Can also filter by entry if specified.

### Target flags

You can use some target flags to filter out targets.

  - **SMART\_TARGET\_FLAG\_IN\_COMBAT\_ONLY = 0x1** 
      - Can only target units in combat
  - **SMART\_TARGET\_FLAG\_OUT\_OF\_COMBAT\_ONLY = 0x2** 
      - Can only target units out of combat
  - **SMART\_TARGET\_FLAG\_UNIQUE\_TARGET = 0x4** 
      - Can only target one unit (stop at the first found)
  - **SMART\_TARGET\_FLAG\_CAN\_TARGET\_DEAD = 0x8** 
      - Can target a dead unit
  - **SMART\_TARGET\_FLAG\_SAME\_FACTION = 0x10** 
      - Can only target a unit of the same faction as the caster
  - **SMART\_TARGET\_FLAG\_MANA\_USER = 0x20** 
      - Can only target unit currently having a mana bar

This correspond to the added **target\_flags** column in the smart_scripts table.

-----

# Modified

Already existing on TrinityCore but with altered arguments.

  - **SMART\_ACTION\_SUMMON\_CREATURE = 12**
      - Added one argument:
          - CreatureID
          - summonType
          - duration in ms
          - attackInvoker
          - **attackVictim**: enable the summoned creature to attack creature's current victim if any.
  - **SMART\_ACTION\_TELEPORT = 62**
      - Added two arguments:
          - mapId
          - **ignoreMap** : Ignore first argument. (mapId 0 is a valid map)
          - **useVisual** : Use spell 41232 as visual.
  - **SMART\_EVENT\_GOSSIP\_SELECT**
      - Added one argument:
          - sender
          - action
          - **any**: Ignore two first argument  (event expires on any option selection)

-----

# Additional templates
  
Templates for SMART\_ACTION\_INSTALL\_AI\_TEMPLATE.

  - **SMARTAI\_TEMPLATE\_CASTER\_SUN = 6**
      - Arguments:
          - spellid
          - repeatmin
          - repeatmax
          - castFlags
      - Description: Pretty much the same as SMARTAI\_TEMPLATE\_CASTER but with better logic. (Made to avoid breaking compat with the TC SmartAI imports.)
  - **SMARTAI\_TEMPLATE\_CASTER\_SUN\_ROOT = 7**
      - Arguments:
          - spellid
          - spellRepeat
          - rootSpellId
          - rootSpellRepeat
      - Description: A caster AI that uses a spell to root the target and move away from it.