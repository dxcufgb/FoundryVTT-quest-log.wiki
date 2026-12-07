# Works with Familiar Faces & Places

**Works with [Dxcufgb's Familiar Faces & Places](https://github.com/dxcufgb/FoundryVTT-familiar-faces)**: when that module is active, a quest giver, an *Acquired at* or *Takes place at* place, and the places, NPCs and factions linked to a reward or a note open their page in Familiar Faces & Places if it has an NPC, place or faction with that name (factions need Familiar Faces & Places 1.2.0 or later). Each user gets a link only to what they can see there; without the module, or without a matching entry, the name stays plain text (or opens its linked document, as before).

The Familiar Faces & Places guide is in [its wiki](https://github.com/dxcufgb/FoundryVTT-Familiar-Faces/wiki); its side of the integration is on [Works with Quest Log](https://github.com/dxcufgb/FoundryVTT-Familiar-Faces/wiki/Works-with-Quest-Log).

## What it adds here

- **Related NPCs**: names from Familiar Faces & Places are suggested, and an NPC opens their Familiar Faces & Places page (or the actor). See [Objectives, Stages and Items](Objectives-Stages-and-Items#related-npcs).
- **NPCs in objectives, stages, notes and clues**: type `@` and the start of a name to link an NPC as `@NPC[<npc id>]{Name}`. See [Objectives, Stages and Items](Objectives-Stages-and-Items#npcs-in-objectives-stages-notes-and-clues).
- `addNpc(id, {name, faceId, uuid, img, hidden})` in the [API](API) takes `faceId`, the id of a Familiar Faces & Places NPC.
