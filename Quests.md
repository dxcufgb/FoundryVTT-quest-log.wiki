# Quests

## The Quest Log tab

The **Quest Log tab in the right sidebar** (the scroll icon, next to Game Settings) is there for every player and the GM. Right-click the tab icon to pop it out into its own window. The switch at the top of the tab shows the **Quests**, the **Quest Rewards** or the **Notes** (see [Quest Rewards](Quest-Rewards) and [Notes](Notes)); each shows how many are active (for Notes: how many there are).

## What a quest holds

**Quests** have a title, a **type** (*Main quest* or *Side quest*), a **chapter**, a **quest giver**, where they were **acquired**, the **places** they take place at, an optional **reward**, a **description**, **tags**, **objectives**, **related NPCs**, **items needed**, **images** and a log of **notes and clues**.

Objectives, stages, items needed and related NPCs have their own page: [Objectives, Stages and Items](Objectives-Stages-and-Items).

## Main quest / Side quest and Chapter

**Main quest / Side quest** and **Chapter** are categories of their own (one per quest), not tags: pick the type at the top of the edit form and type the chapter (it suggests the chapters already used). Main quests have a crown, side quests a compass, in the list and on the quest.

Worlds whose quests use tags for this (*Main quest*, *Side quest*, *Main story*, *Chapter 3* …) get a one-time question for the GM:

- **Convert** turns those tags into the categories (only for quests that don't have a type or chapter yet; other tags stay).
- *Ask me later* asks at the next start.
- *Keep the tags* never asks again.

It can also be run from a macro: `game.modules.get("dxcufgbs-quest-log").api.convertCategoryTags()`.

## Places, quest giver and links

- **Takes place at** can hold several places: type a place and press **Enter** or type a **comma**, and it becomes a token below the field; **×** removes it again (Backspace in the empty field removes the last one). The pin button adds the scene you're on. Every place can be hidden from players on its own.
- Drop an actor (or a token) on the quest giver to link it: its portrait is shown and the name opens its sheet.
- The location fields suggest places already used and the names of your scenes; the pin button fills in (or adds) the scene you're on.
- Drop actors, items, journal entries or scenes into any text to link them (`@UUID` links work everywhere).

With [Dxcufgb's Familiar Faces & Places](Works-with-Familiar-Faces-and-Places) active, the quest giver and the places open their page there.

## Quest status

*Active*, *Completed* or *Failed*. Tick the circle in the list to complete (or reopen) a quest; the quest window also has **Complete**, **Fail** and **Reopen** buttons, and the list's right-click menu has all of them.

When a quest with something in its *Reward* field is completed, the GM is asked whether to add it to the Quest Rewards; see [Quest Rewards](Quest-Rewards#when-a-quest-is-completed).

## Notes and clues

A running log per quest showing who wrote each entry and when. Switch an entry between note and clue at any time, edit or delete your own entries, and filter the log by notes or clues.

The quest window also lists the rewards that came from the quest and the party's notes about it; see [Quest Rewards](Quest-Rewards) and [Notes](Notes).

## Images

**Images** on quests and on notes: upload from your computer, **paste** an image straight into the text box, **drop** image files in, or (if your role may browse files) pick one already on the server. Click an image to view it full size; the GM can show it to everyone from there. Big photos are shrunk to at most 1600 px (WebP) before upload.

Players without Foundry's *Upload new files* permission can still add images: their upload goes through the GM's client, so a GM must be online for that.

Uploads go to the **Image folder** set in [Settings](Settings).
