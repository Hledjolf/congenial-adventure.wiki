# Level 1 - near parity

### Basic balance
Level 1 Monster (dps * hp / hit and damage reductions) = 0.8 * level 1 PC (dps * hp / hit and damage reductions)

(This is another form of the "combat equation", where each combatant's hp is divided by the other's DPS, which equals the time they can survive a toe-to-toe fight.)

In this formula, a level 1 PC can count on defeating a lv 1 monster, with a little bit of health remaining.  
- Does this assume that the PC (melee, at least) is well-equipped in full light grey, which could be acquired through crafting or questing?  
- That he has some basic skill with his weapon, that could be acquired through practice of some kind?

Interesting to note that this equation has four separate variables to play with -- dps, hp, hit reduction, damage reduction.  This doesn't even account for variations in skill damage effects -- DoT, DD, or even AE (which should probably come in later.)

It's good to note that defense-oriented builds have to sacrifice _time_ in terms of mobs-per-hour, which is proportional primarily to dps.  Imposing a downtime cost on dps -- medding to regain nuke mana for example, or faster healing for tanks -- is one way to balance this.

# Equipment power curve
There are 20+ pieces of equipment.  Let's baseline a ~20% total boost for all of them to light grey.  (0.8 dB total, roughly 0.04 dB each).  

Note: inventory bonuses are typically arithmetic, adding a few points to Armor Class or other stat -- only total hp bonus, total dps bonus, total damage avoidance bonus, and total damage mitigation bonus, are actually multiplicative.  That first +1 to hp affects the Basic Balance equation more than the 100th +1 to hp.

So, calculating the recommended value of the bonus based on dB will slightly overshoot the actual value of the bonus.  Still, it's not a bad way to establish a roughly accurate range for a given quality, or assign a quality based on the range of values (taking type of bonus into account.)

Inflation hits almost immediately -- should total white be ~25%?  Are those bonuses even noticeable?  White 30%, blue 35%, purple 40%, orange 45%.  Or white 30% (1.14 dB), green 40% (1.46 dB), blue 50% (1.76 dB), purple 60% (2.04 db), orange 70% (2.3 dB right there). 

Grey: Baseline AC for a particular level.  (0.06 dB ea)
White: More AC for that particular level.  (0.07 dB ea)
Green: Boost to AC, minimal to one stat / dps.  (0.08 dB ea)
Blue: Boost to AC, stat / dps, hp (0.09 dB ea)
Purple: Boost to AC, stat, hp, mitigation or dodge (0.1 dB ea)
Orange: Topped out AC for particular level, stat, hp, mitigation, dodge, special effects, (.11 dB ea)

Front-load AC / hp / mitigation / avoidance for survivability, back-load damage for effectiveness; doesn't work for standoff / kite classes

An interesting application here, is the 

# Stat power curve
- How big a variation range can you have in STR, which boosts DPS? 
- How big a variation range can you have in AGI, which boosts damage avoidance?


# Challenge Level

Basic equation from EQ: Level n Monster (dps * hp / hit and damage reduction) = Level n+10 PC (dps * hp / hit and damage reduction)

Speculation: basic power curve: 2x for 5 levels.  This equals 4x PCs at level n, equal one monster lv n.  Group of six (1 tank, 3 dps, 1 healer, 1 crowd control / buffer) takes on an even con.

I like this for a challenge, but it only works with a critical mass of players.