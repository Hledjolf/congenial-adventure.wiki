The foundation is:

- Basic raw stat / skill numbers 

	- Raws can only update on specific events like leveling up
	- Keep a log of these events for each toon, for troubleshooting
	- Stretch goal: If there are choices regarding the path you select,  
		talent points or AAs or similar,
		construct a template that automatically updates when you ding

	Adjustment path: Effects adjust raws, raws adjust 

- Calculate adjustments based on Skills

	Skills can change just about any stat
	All skill adjustments are packed into a single structure
	- Stretch goal, "validate structure" which recalculates this structure based on skills

- Calculate adjustments based on Inventory
	- Stat 

(Updates when items are equipped and unequipped)

- Calculate adjustments based on Effects

Base stats should either be trimmed, or assigned "covariance" to represent their similarity
	- If you've worked one of these stats up to be max for your level, that contributes
		to the advancement of others
	- Why bother with the differences?  Well, different skills and abilities from different zones 
		could be tied to different 

Notes on Inventory items:
- Ideally, most inventory loot items would be generated a la Ultima Online, with randomized stat bonuses.
	- Like Soulash, these bonuses would be based somewhat on the zone's available materials
		and tagged accordingly.
	- Like WoW, they would be created at 6 levels of rarity / power: 
		- light grey, white, green, blue, purple, orange 
		- Each color is specifically tied to a level on the power curve, to control drop quality.
	- You have a couple of dozen resists.  
		- Any given zone will only challenge 5 of them.
		- Any given piece of armor (random orange) will only protect against 7 of them, at most
- Players have "mannequins" which store your armor sets.  
	- You start with 5, and can gain a few as you level.
	- You also gain one special mannequin for each zone, which appears after a basic quest there
		that helps establish the lore for the zone.
		- This special mannequin tracks how many pieces of Legendary you've collected for that zone
	- Every zone will have a set of "Legendary armor" for your skillset, 
		- which is designed to be near-optimal for the zone, 
		- with exactly the right resists, for example.
		

