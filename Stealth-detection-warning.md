The Stealth detection warning is about the behavior of creature have when you're just outside their stealth detection range. 

Some sources:
* http://www.wowhead.com/spell=1784/stealth#comments
* http://www.wowwiki.com/Stealth_%28mechanic%29?oldid=1697680
* http://wow.gamepedia.com/index.php?title=Stealth&oldid=388581

<h1>Stealth detection warning</h1>
<p>Here is an code-illustrated explanation of how the stealth detection warning is currently done on Sunstrider. Don't hesitate to go check the sources if a function is unknown to you, it probably just got renamed somewhere along the way.</p>
<p>I tried to explain what I did and why so that you can adapt the code more easily if need be.</p>
<ol>
<li>
<p>Stealth detection has now three possible results instead of two, that we'll define as follow</p>
<pre><code>enum StealthDetectedStatus
{
    DETECTED_STATUS_NOT_DETECTED,
    DETECTED_STATUS_WARNING, //almost detected
    DETECTED_STATUS_DETECTED,    
};
</code></pre>

<p>Our function <code>Unit::CanDetectStealthOf</code> now returns this information instead of a boolean.</p>
<pre><code>StealthDetectedStatus Unit::CanDetectStealthOf(Unit const* target, float targetDistance) const
{
    ...
    //conditions + max visible distance calculation
    ...
    float diff = targetDistance - visibleDistance;
    if(diff &lt; 0.0f)
        return DETECTED_STATUS_DETECTED;
    else if (diff &lt;= STEALTH_DETECT_WARNING_RANGE)
        return DETECTED_STATUS_WARNING;
    else // diff &gt; STEALTH_DETECT_WARNING_RANGE
        return DETECTED_STATUS_NOT_DETECTED;
}
</code></pre>

<p>with <code>STEALTH_DETECT_WARNING_RANGE</code> defined as 3.0f.</p>
</li>
<li>
<p>We need a new function to determine if a creature can start a stealth warning, that we'll call a &quot;SuspiciousLook&quot;</p>
<p>Here we have <code>bool Creature::CanDoSuspiciousLook(Unit const* target) const</code>, which is defined as follow:</p>
<pre><code>bool Creature::CanDoSuspiciousLook(Unit const* target) const
{
    if(   IsInCombat()
       || IsWorldBoss()
       || IsTotem()
      )
        return false;

    // cooldown not ready
    if(m_stealthWarningCooldown &gt; 0)
        return false;

    if(target-&gt;GetTypeId() != TYPEID_PLAYER)
        return false;

    if(target-&gt;GetVisibility() != VISIBILITY_GROUP_STEALTH)
        return false;

    //only if creaure is currently using an idle movement generator, we don't want to start warning when fleeing, chasing, ...
    if(GetMotionMaster()-&gt;GetMotionSlotType(MOTION_SLOT_ACTIVE) != NULL_MOTION_TYPE
       || GetMotionMaster()-&gt;GetMotionSlotType(MOTION_SLOT_CONTROLLED) != NULL_MOTION_TYPE)
        return false;

    return true;
} 
</code></pre>

<p>Creature has now a <code>m_stealthWarningCooldown</code> private attribute, a timer decremented at each update in Creature::Update (the position in it does not matter). This attribute is initialized at 0.</p>
<pre><code>DecreaseTimer(m_stealthWarningCooldown, diff);
</code></pre>

</li>
<li>
<p>We need a function to start a suspicious look</p>
<pre><code>void Creature::StartSuspiciousLook(Unit const* target)
{
    m_stealthWarningCooldown = SUSPICIOUS_LOOK_COOLDOWN;

    GetMotionMaster()-&gt;MoveSuspiciousLook(target, SUSPICIOUS_LOOK_DURATION);
    SendAIReaction(this, AI_REACTION_ALERT);
}
</code></pre>

<p>with</p>
<pre><code>#define SUSPICIOUS_LOOK_COOLDOWN 16000
#define SUSPICIOUS_LOOK_DURATION 5000
</code></pre>

<p>SendAIReaction is defined as:</p>
<pre><code>void Unit::SendAIReaction(Unit const* target, AIReaction reaction)
{
    WorldPacket data(SMSG_AI_REACTION, 12);
    data &lt;&lt; uint64(target-&gt;GetGUID());
    data &lt;&lt; uint32(reaction); 
    SendMessageToSet(&amp;data, true);
}
</code></pre>

<p>MoveSuspiciousLook is defined as</p>
<pre><code>void MotionMaster::MoveSuspiciousLook(Unit const* target, uint32 timer)
{
    if (_owner-&gt;HasFlag(UNIT_FIELD_FLAGS, UNIT_FLAG_DISABLE_MOVE))
        return;

    TC_LOG_DEBUG(&quot;misc&quot;, &quot;Creature (Entry: %u GUID: %u) almost detected target %u (timer: %u)&quot;,
        _owner-&gt;GetEntry(), _owner-&gt;GetGUIDLow(), target-&gt;GetGUID(), timer);

    Mutate(new SuspiciousLookMovementGenerator(_owner, target, timer), MOTION_SLOT_ACTIVE);
}
</code></pre>

</li>
<li>
<p>The <code>SuspiciousLookMovementGenerator</code> is the movement generator handling the creature orientation and the restoring of the orientation. This is quite similar to the distract movement generator.</p>
<p><code>SuspiciousLookMovementGenerator.h</code>:</p>
<pre><code>#ifndef TRINITY_SUSPICIOUSLOOKMOVEMENTGENERATOR_H
#define TRINITY_SUSPICIOUSLOOKMOVEMENTGENERATOR_H

#include &quot;MovementGenerator.h&quot;

/** Look towards the target for given time, and restore orientation afterwards.
    Does not restore orientation on premature ending. */
class SuspiciousLookMovementGenerator : public MovementGenerator
{
    public:
        explicit SuspiciousLookMovementGenerator(Unit const* owner, Unit const* target, uint32 timer);

        void Initialize(Unit*) override;
        void Finalize(Unit*, bool) override;
        void Reset(Unit* owner) override{ Initialize(owner); }
        bool Update(Unit*, uint32) override;
        MovementGeneratorType GetMovementGeneratorType() override { return STEALTH_WARN_MOTION_TYPE; }

    private:
        uint32 m_timer;
        float originalOrientation;
        float targetOrientation;
};

#endif //TRINITY_SUSPICIOUSLOOKMOVEMENTGENERATOR_H
</code></pre>

<p><code>SuspiciousLookMovementGenerator.cpp</code>:</p>
<pre><code>#include &quot;SuspiciousLookMovementGenerator.h&quot;
#include &quot;Creature.h&quot;

SuspiciousLookMovementGenerator::SuspiciousLookMovementGenerator(Unit const* owner, Unit const* target, uint32 timer) : 
    m_timer(timer), 
    originalOrientation(owner-&gt;GetOrientation()), 
    targetOrientation(owner-&gt;GetAngle(target)) 
{ }

void SuspiciousLookMovementGenerator::Initialize(Unit* owner)
{
    owner-&gt;SetFacingTo(targetOrientation);
}

void SuspiciousLookMovementGenerator::Finalize(Unit* owner, bool premature) 
{
    if(!premature)
        owner-&gt;SetFacingTo(originalOrientation); // &quot;Hmm, must have been the wind&quot;
}

bool SuspiciousLookMovementGenerator::Update(Unit* owner, uint32 time_diff)
{
    //stop being suspicious if a control was applied, we've got other things to worry about
    if(owner-&gt;GetMotionMaster()-&gt;GetMotionSlotType(MOTION_SLOT_CONTROLLED) != NULL_MOTION_TYPE)
        return false;

    //stop generator if creature entered combat, just to be sure
    if(owner-&gt;IsInCombat())
        return false;

    if (time_diff &gt; m_timer)
        return false;

    m_timer -= time_diff;
    return true;
}
</code></pre>

</li>
<li>
<p>For simplicity <code>CanDoSuspiciousLook</code> could check itself for stealth warning range with <code>Unit::CanDetectStealthOf</code>, but that would have us do two stealth distance calculation instead of one at each update so instead I choose to have the <code>canStartAttack</code> function (named CanAggro on Sunstrider) return the reason why we couldn't attack. I also think this could be useful somewhere else.</p>
<p>So it now returns this:</p>
<pre><code>enum CanAttackResult
{
    CAN_ATTACK_RESULT_OK,
    CAN_ATTACK_RESULT_DEAD, //target is dead (really dead, not feign death)
    CAN_ATTACK_RESULT_FEIGN_DEATH,
    CAN_ATTACK_RESULT_CIVILIAN, //create is civilian
    CAN_ATTACK_RESULT_NOT_ACCESSIBLE, //isInAccessiblePlaceFor
    CAN_ATTACK_RESULT_TOO_FAR_Z, //target is higher than CREATURE_Z_ATTACK_RANGE
    CAN_ATTACK_RESULT_TOO_FAR, //target is further than attack distance
    CAN_ATTACK_RESULT_NOT_IN_LOS, //not in Line of Sight
    CAN_ATTACK_RESULT_FRIENDLY, //target is friendly
    CAN_ATTACK_RESULT_TARGET_FLAGS, //could not attack because of target flags
    CAN_ATTACK_RESULT_CANNOT_DETECT_INVI, //target cannot be detected because it's invisible to us
    CAN_ATTACK_RESULT_CANNOT_DETECT_STEALTH, //target cannot be detected because it's stealthed from us
    CAN_ATTACK_RESULT_CANNOT_DETECT_STEALTH_WARN_RANGE, //target cannot be detected because it's stealthed from us but is in warn range
    CAN_ATTACK_RESULT_OTHERS, //all others reason
}
</code></pre>

<p>I will copy here our <code>CanAggro</code> and <code>CanAttack</code> functions but those may have changed a bit. The only thing to do was to change the true or false return values with values in the enum.</p>
<pre><code>CanAttackResult Creature::CanAggro(Unit const* who) const
{
    if(isCivilian())
        return CAN_ATTACK_RESULT_CIVILIAN;

    if(!who-&gt;isInAccessiblePlaceFor(this))
        return CAN_ATTACK_RESULT_NOT_ACCESSIBLE;

    if(!CanFly() &amp;&amp; GetDistanceZ(who) &gt; CREATURE_Z_ATTACK_RANGE)
        return CAN_ATTACK_RESULT_TOO_FAR_Z;

    if(!IsWithinDistInMap(who, GetAttackDistance(who)))
        return CAN_ATTACK_RESULT_TOO_FAR;

    CanAttackResult result = CanAttack(who, false);
    if(result != CAN_ATTACK_RESULT_OK)
        return result;

    if(!IsWithinLOSInMap(who))
        return CAN_ATTACK_RESULT_NOT_IN_LOS;

    return CAN_ATTACK_RESULT_OK;
}
</code></pre>

<hr />
<pre><code>CanAttackResult Unit::CanAttack(Unit const* target, bool force /*= true*/) const
{
    ASSERT(target);

    if (force) {
    if (IsFriendlyTo(target))
            return CAN_ATTACK_RESULT_FRIENDLY;
    } else if (!IsHostileTo(target))
        return CAN_ATTACK_RESULT_FRIENDLY;

    if(target-&gt;HasFlag(UNIT_FIELD_FLAGS,
        UNIT_FLAG_NON_ATTACKABLE | UNIT_FLAG_NOT_SELECTABLE | UNIT_FLAG_IMMUNE_TO_PC))
        return CAN_ATTACK_RESULT_TARGET_FLAGS;

    if(target-&gt;GetTypeId()==TYPEID_PLAYER &amp;&amp; ((target-&gt;ToPlayer())-&gt;IsGameMaster() || (target-&gt;ToPlayer())-&gt;isSpectator())
       || (target-&gt;GetTypeId() == TYPEID_UNIT &amp;&amp; target-&gt;GetEntry() == 10 &amp;&amp; GetTypeId() != TYPEID_PLAYER &amp;&amp; !IsPet()) //training dummies
      ) 
       return CAN_ATTACK_RESULT_OTHERS; 

    // feign death case
    if (!force &amp;&amp; target-&gt;HasFlag(UNIT_FIELD_FLAGS_2, UNIT_FLAG2_FEIGN_DEATH)) {
        if ((GetTypeId() != TYPEID_PLAYER &amp;&amp; !GetOwner()) || (GetOwner() &amp;&amp; GetOwner()-&gt;GetTypeId() != TYPEID_PLAYER))
            return CAN_ATTACK_RESULT_FEIGN_DEATH;
        // if this == player or owner == player check other conditions
    } else if (!target-&gt;IsAlive()) // real dead case ~UNIT_FLAG2_FEIGN_DEATH &amp;&amp; UNIT_STATE_DIED
        return CAN_ATTACK_RESULT_DEAD;
    else if (target-&gt;GetTransForm() == FORM_SPIRITOFREDEMPTION)
        return CAN_ATTACK_RESULT_OTHERS;

    //Sathrovarr the Corruptor HACK
    if (target-&gt;GetEntry() == 24892 &amp;&amp; IsPet())
        return CAN_ATTACK_RESULT_OTHERS;

    if ((m_invisibilityMask || target-&gt;m_invisibilityMask) &amp;&amp; !CanDetectInvisibilityOf(target))
        return CAN_ATTACK_RESULT_CANNOT_DETECT_INVI;

    if (target-&gt;GetVisibility() == VISIBILITY_GROUP_STEALTH)
    {
        StealthDetectedStatus stealthDetectStatus = CanDetectStealthOf(target, GetDistance(target));
        if(stealthDetectStatus == DETECTED_STATUS_NOT_DETECTED)
            return CAN_ATTACK_RESULT_CANNOT_DETECT_STEALTH;
        else if(stealthDetectStatus == DETECTED_STATUS_WARNING)
            return CAN_ATTACK_RESULT_CANNOT_DETECT_STEALTH_WARN_RANGE;
    }

    return CAN_ATTACK_RESULT_OK;
}
</code></pre>

</li>
<li>
<p>We now can finally use all this stuff in the <code>void CreatureAI::MoveInLineOfSight(Unit *who)</code> function. Also the <code>CreatureEventAI::MoveInLineOfSight</code> need to be updated the same way, and maybe others AI you have any.</p>
<p>The following code</p>
<pre><code>if(me-&gt;CanAggro(who)) //CanAggro == old canAttackStart
{
    who-&gt;RemoveAurasByType(SPELL_AURA_MOD_STEALTH);
    AttackStart(who);
}
</code></pre>

<p>becomes</p>
<pre><code>CanAttackResult result = me-&gt;CanAggro(who);
if(result == CAN_ATTACK_RESULT_OK) {
    who-&gt;RemoveAurasByType(SPELL_AURA_MOD_STEALTH);
    AttackStart(who);
} else if(   result == CAN_ATTACK_RESULT_CANNOT_DETECT_STEALTH_WARN_RANGE
          &amp;&amp; me-&gt;CanDoSuspiciousLook(who))
{
    me-&gt;StartSuspiciousLook(who);
}
</code></pre>

</li>
<li>
<p>Done !</p>
</li>
</ol>
<p>PS:
Note that I'm not fully satisfied with the solution given to the problem described at point 5, if you got any suggestion on how to structure this I'd like to hear it.</p>

</body>
</html>
<!-- This document was created with MarkdownPad, the Markdown editor for Windows (http://markdownpad.com) -->

</html>
