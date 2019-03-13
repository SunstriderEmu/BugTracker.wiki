* Set the `UNIT_DYNAMIC_FLAGS` field to `UNIT_DYNFLAG_DEAD`. This will make the creature health appear as 0 ("dead" in original UI).
* Set the `UNIT_FIELD_FLAGS_2` to `UNIT_FLAG2_FEIGN_DEATH`. This will play the dead animation.

You may also want to set `UNIT_FIELD_FLAGS` to `UNIT_FLAG_NOT_SELECTABLE` in some cases.

Note that all this will not make the creature passive, you'll also need to change the react state of the creature with `creature->SetReactState(REACT_PASSIVE)`

Note that to make the creature not rotating if they have a gossip, you need to add the `UNIT_FLAG_STUNNED`.

Check spell 29266 to apply all that at once.