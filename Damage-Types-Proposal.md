> Taken from Discord discussion - needs cleanup and details to be usable.

I'm 100% in favour of heat and EM damage systems that can work totally separate from regular damage. How I picture it - these would be separate health counters with their own maxima and minima (probably defaulting to 100 to support old mods), gain multipliers and damage multipliers (again with reasonable defaults). These would have some specific effect (maybe overwritable for the actor by lua) as they increase, maybe based only on reaching their maxima or maybe based on percentage reached.

E.g. Heat:
A ronin dude might have 0 BaseHeat and 100 MaxHeat, a HeatMultiplier of 2 and a HeatDamageMultiplier of 5 - this would mean they catch fire quick and high heat hurts them a lot.
A coalition medium might have 0 BaseHeat and 100 MaxHeat, a HeatMultiplier of 1.75 and a HeatDamageMultiplier of 2 - this would make them better protected than ronin but still fairly vulnerable to heat damage
An imperatus combat robot might have some BaseHeat cause it runs hot (let's say 30) but 200 MaxHeat, a HeatMultiplier of 0.2 and a HeatDamageMultiplier of 1 - so it's hard to heat them to the point where they take damage and high heat doesn't hurt them a ton

E.g. EM:
The same ronin dude would have 0 BaseEM and 100 MaxEM, an EMMultiplier of 0 and an EMDamageMultiplier of 0 - this would mean ronin can't be EM'd in any way.
The same coalition medium would have 0 BaseEM and 100 MaxEM, an EMMultiplier of 0.05 and an EMDamageMultiplier of 0 - this would mean that, cause they're brain controlled troops, they can be affected by significant bursts of EM (e.g. Grandfrag's favourite ronin signal jammer)
The same imperatus combat robot might have 0 BaseEM and 100 MaxEM, an EMMultiplier of 2 and an EMDamageMultiplier of 1 - this would make them particularly vulnerable to EM damage, even taking actual damage from it

Additional complexity could be added with cooldown rates and stuff.