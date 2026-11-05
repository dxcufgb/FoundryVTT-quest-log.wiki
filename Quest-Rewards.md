# Quest Rewards

**Quest Rewards**: the second view of the tab, for the things the party got and can use whenever they like (a favour, a scroll, a free night at the inn, a magic item with charges). Players and the GM add them with *New Reward*.

## What a reward holds

A reward has a **name**, an **image**, a **description**, the **quest it came from**, and **links** to any number of places, NPCs, factions and other things. Drop an actor, scene or journal entry on the links field to link the document (it opens from the reward window); click a link's icon to change whether it is a place, NPC, faction or other. Drop an item on the name to use its name, image and a link to it.

## Uses

**Uses**: a reward has *No limit* (available for as long as the party plays) or a number of uses. It is received full (*5/5 uses*); **Use** (in the list, in the reward window or in the right-click menu) counts one down (*4/5*), and when none are left (*0/5*) it moves from the active rewards to the **claimed** ones.

- *Undo last use* takes back a misclick.
- *Refill* fills it again.
- *Mark claimed* / *Make active again* move a reward by hand.

The reward window lists who used it and when. Two players using a reward at the same moment both count.

### One each

**Per character** (the checkbox under the number of uses) gives a reward "one each" (a potion each, a pinch of ash each): the number becomes the uses per character, and the total follows the size of the party. The form shows the total now (*2 × 4 = 8 uses now*) and the reward shows *(2 per character)* next to its uses. When the party grows or shrinks, the total changes with it; uses already spent still count. How the party is counted is set with *Party size for "one each" rewards* in [Settings](Settings).

## The list

The list has *Active*, *Claimed* and *All* filters, a search (names, descriptions, links and the quest), and can be grouped by *Quest*, *Place*, *NPC*, *Faction* or *Other link* (a reward with several places shows under each).

Right-click a reward for *Open*, *Use once*, *Undo last use*, *Refill*, *Mark claimed* / *Make active again*, *Open the quest*, *Copy reward link* (`@Reward[id]{label}` for journals and chat), *Hide from players* / *Reveal to players* (GM) and *Delete*. See [Quest Links](Quest-Links).

## Adding a reward from the game

Right-click a **chat message**, a **journal entry**, a **journal page** or an **item** in the Items sidebar → *Add as a Quest Reward…*, or select text and choose *Add selection as a quest reward…*, to open the reward form filled in from it.

The quest window lists the rewards that came from the quest, with an *Add Reward* button that fills in the form from the quest (its reward text, quest giver and places).

## When a quest is completed

**When a quest is completed** and has something in its *Reward* field, the GM is asked whether to add it to the Quest Rewards (setting *Offer quest rewards on completion*). The reward text is split into items (*200 gp, 3x Potion of Healing, Wand of Webs (7 charges)*): untick what shouldn't be added, fix the names, and each item opens a reward form filled in from the quest (name, number of uses, the quest, its quest giver and places as links) for the GM to check and save. Only GMs are asked: the GM who completed the quest, or the GM in charge when a player completed it.

## Hidden rewards (GM)

**Hidden rewards (GM)**: like quests, a reward can be hidden from players and revealed later. A reward from a hidden quest stays hidden until the quest is revealed.

With [Familiar Faces & Places](Works-with-Familiar-Faces-and-Places) active, a reward's places, NPCs and factions open their page there.
