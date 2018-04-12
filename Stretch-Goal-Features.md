This page lists some ideas that might be fun or interesting, but are backburnered until sufficient interest comes along for one of them.

## Confirmed and Upcoming

These ideas are 100% happening, but haven't been fully formulated yet:

- holiday events: Valentine's, St Patrick's, Easter, 4th of July, Halloween, Christmas, November, back to school, new years, all items should expire after 30 days, and all events should last 30 days. possible ideas:
   - event tokens gained by doing events and can be spent at event specific vendors
   - halloween: You should make a the evil dead questline.... you have to protect these commoners from an evil and lead them across an area, when you lose one it turns into a blood thirsty demon zombie that is like a mini lair. If you don't move fast enough the thing chasing you catches up and kills them all, turning them all and you lose the quest and die a horrific death
   - christmas: add in Krampus. And have midget evil elves tie Santa up and Krampus hands presents,casts a spell on the players during the fight that makes all the instant resp awn elves attack that Player for 5 rounds. In another 20 rounds he hands out another present randomly. And if you don't open the present he hands you or have hand open to accept it you instantly lose 90% of your health and mana along with a -75% damage debug until another present gets handed out

- **instead of prestige classes (no more of this)**, maybe work out a skill tree that you can earn (some) traits along the way. this way, a lot of spells can be worked into the game, and the various specs can be nodes on the tree. a silver purchase could be to do a full reset of your trait points, whereas there would be a quest to do it slowly (a few nodes at a time). you would gain trait points based on your highest relevant skill (thievery for thieves, conjuration, restoration etc, and your highest weapon skill for warriors). you should also get trait points for leveling up (both times, you would learn from the trainer). some skills for warriors for example would be martial damage + 50%, or bladed weapons +50%, or whatever. not that high of a number, but it could categorize weapons like that. Maybe make some skills have a required skill, and some skills have a required level. Warriors should get skill points based on their highest weapon skill.
- Global trading post for buying and selling items. Specific details tbd. Possibly called "market board" where the npc looks like an actual market board (sprite 4-7 in decor). Not usable by test accounts. Shouldn't allow tied items. Should also obliterate any custom stats on the items posted, and only store the item id, prices, and who it was posted by at what price, and how many are available. Will need a place to pick up bought items. Should block items that have an encrust (like molds). GW2 inspired features. Rate-limited REST API that requires auth token (?). Taxes vary based on region bought/listed (listing fee) - GM Castle 1%, Antania 5%.
- Player Housing. Home instance would have daily gathering nodes that provide better materials. Possibly also have home NPCs. Possibly, be able to have butler npc that can be renamed + can perform tasks like listing on the market, etc. Should be customizable in similar ways to guild halls.
- Guilds. Possibly, auto-create discord channels for each guild (as well as roles) and assign a guild role (and unassign) when a user is tagged or untagged to a guild. Guild lockers could be shared across all guild members. Guilds could get their own instanced guild hall (which would requireGuild instead of requireParty on entrance). GMs should automatically be assigned to a GM guild. Tester accounts should be assigned to a TEST guild. Guild halls should be customizable in ways TBD. Buildings? Building levels? Crafters? Upgradeable? Possibly, guilds are account-wide instead of character-specific. It should be planned that there be multiple guild halls and a guild can choose one.
- leaderboards. May need a rudimentary analytics service or some such to go along with it. Score could be total experience gained. Could also track lair kills, and other cool stuff. Should be tracked per character.
   - Instanced Dungeon Leaderboards (from the time your party enters to the time it opens the chest area - score is recorded and associated with the player names who did the run. would need considerations like players that are overleveled facerolling the dungeon, etc, so maybe have a "best per 10 levels" bracket system)

## Chopping Block

These ideas are on the chopping block, and will probably not be happening (but are kept here until a firm decision is made):

- Quest Log
- a possible gem compressor which lets gems exist as a stack  (for storage, used in encrusting)
- succor pouch (pouch just for succor - possibly, instead, succors do not take up any physical space and you can click to go to a place)
- Key ring (pouch just for keys - possibly, instead, keys do not take up any space physically)

## Idea Pool

These ideas have neither been confirmed nor denied, but are up until there's either interest in them or they become necessary for some other reason.

- dummy lockers that open up a region but do not have an id of their own
- see the raw stat bonuses of an item
- a tablet interface
- loot boxes that require keys
- tanner that has a "maxTanLevel" which will only tan creatures up to a certain level (making an incentive to add hidden tanners)
- offhand items that change the element of attacks
- disintegrate, passwall, door. possible implementation: have a specific "passable" region, where you can interact with certain walls. if a wall is passable, it: can be made into a door (which is removed when the door is closed), can be walked through with passwall, and can be disintegrated or blasted (which changes the sprite for a while, makes it walkable, and makes it visible)
- monsters casting power words and revive
- item locks. you should be able to use a command to lock or unlock an item. if it's locked, people cannot enchant it, forge it, or alchemize (or any trade skill) without it being unlocked (unless they own the item). it should be prevented from going into the container by Container#canAddToContainer (only for trade skill containers), instead of requiring lock checks on all of the related functions.
- mail system?
- scalable items (scale their stats with you)
- Some form of offline progress, crafting, etc.
- better browser support for edge
- analytics for in game events. this would track: specific item drops, specific boss kills, different skills used, items bought, npcs used (tradeskills, repair, alchemist, etc). [possible setup](https://twitter.com/kiniamaro/status/966832500537511939)
- Achievements (like getting level X in a class, killing X boss, etc). Possibly, an account option to announce to discord.
- A global player viewer (and also leaderboards, see below) (and also instanced dungeon leaderboards) that would let you view lockers, loadout (belt, pouch, sack, equipment) as well as vital stats about the character. Logging in could let you do things like move gear around lockers, etc? Possibly incorporate dungeon leaderboards in here. You should also be able to see the trade skill containers and their values for each char (ore, dust, etc). Could show market board items, offer market board search too.
- Birthday gifts for characters on their birthdays.
- Actual NPC schedules (maybe a day/night cycle to go along with this?)
   - If the day night cycle is done, there should be a dropdown in the top right when you click the timer to show "server time" "rair time" and "daily reset timer" - server time is GMT, rair time would be whatever arbitrary schedule, and the daily reset timer is what it is right now
- Procedural Dungeons (dungeons that are generated anew each time they're entered). should have random traps, creatures, treasure chests.
- Dungeon Difficulty Enhancements, one or more of:
  - Autoscaled Dungeons (when the party leader enters a dungeon, the party is locked, and the dungeon will scale in difficulty based on the number of players in the party - an average of 4 is assumed, so it scales down with 2, scales up with 6 - perhaps +- 12.5% stats per person gained or lost)
  - Dungeon Tiers (dungeons get scaled up based on the "tier" you want it to be - double, triple, etc the difficulty, more mechanics, etc)
- npcs grabbing items from the ground to dual-wield or throw from their offhand
- Set Bonuses - items that work well in a set give a further bonus
- Conversational dialog boxes for NPC chat
- An actual face (probably something silly like googly eyes) that shows different faces when poisoned, dead, alive, etc
- Apply party abilities to whole party
- LFG to get people in parties easier
- diminishing returns for instanced dungeons
- key combining - store an array of all key ids a key represents, mash desc together? - maybe forge a set of keys for a zone
- character loadout manager for quick swapping equipment sets
- jumping onto air to teleport somewhere else. like, onto the air from the top of the tower, down to the bottom. would need to do significant damage/possibly death in some cases
- allow green npcs to die, and town raids to kill green npcs
- weather, allow weather changes. in certain areas, weather constantly casts spells on its tile. convert maze darkness to this!
- add your own music (similar to debug spritesheets)
- Premium perks (silver shop): 
  - portable tradeskill utilities? buy them for home instance?
  - cosmetic, add color filter to your gear items
  - consumables to summon temporary alchemist, zarn, shop, etc
  - purchase more max teleports per character?
  - RNG box that might contain temp alchemist, trade skill, etc (buy a key to open it)
  - Regen Rock, buy for 100s or find randomly in the world
  - buy 100RP for all characters

# Unexplored Optimization Techniques

Only send monsters to players that are visible to them and a radius around them, instead of sending them all, always.