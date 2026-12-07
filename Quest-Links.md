# Quest links

## Quest links in journals

**Quest links in journals**: write `@Quest[<quest id>]{label}` in a journal page (or chat) to link a quest; right-click a quest in the list → *Copy quest link* to get one. Clicking it opens the quest. For the GM, a link to a hidden quest is dashed and has a **Reveal** button, so an adventure's text can say *"reveal this quest now"* right where it happens. Players see a link only to quests they can see.

## Links to one part of a quest

One stage, objective, note or clue can be linked the same way: `@Quest[<quest id>/stages/<stage id>]{label}` (or `/objectives/`, `/notes/`, `/locations/` for a place, `/items/` for an item needed, `/npcs/` for a related NPC). For the GM a hidden part's link has an **Unhide** button. Players only ever see a part link's label, as plain text.

## Rewards and notes

- *Copy reward link* in a reward's right-click menu gives `@Reward[id]{label}` for journals and chat.
- *Copy note link* in a note's right-click menu gives `@PartyNote[id]{label}` for journals and chat.

## NPCs

With [Familiar Faces & Places](Works-with-Familiar-Faces-and-Places) active, `@NPC[<npc id>]{Name}` links an NPC; see [Objectives, Stages and Items](Objectives-Stages-and-Items#npcs-in-objectives-stages-notes-and-clues).

All link formats are listed on the [API](API#from-another-module) page.
