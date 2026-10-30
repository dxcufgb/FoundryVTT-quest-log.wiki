# Troubleshooting

**Players can't use the quest log yet.**
The first time a GM opens the world after enabling the module, the quest log is set up. Players can use it from then on, with or without a GM online. Before that, `createQuest` in the [API](API) returns `null`.

**A player can't add images.**
Players without Foundry's *Upload new files* permission can still add images: their upload goes through the GM's client, so a GM must be online for that.

**Images are missing after moving the log to another server.**
Images are saved as file paths, not embedded: copy the image folder along when moving to another server. See [Import and Export](Import-and-Export).

**The right-click menu replaces the normal one on selected text.**
Hold **Shift** while right-clicking to get the normal menu, or turn off **Right-click menu for selected text** in [Settings](Settings).

**The quest log is gone.**
Quests, quest rewards and notes live in two hidden journal entries, *Quest Log (module data, shared)* and *Quest Log (module data, GM only)*. Don't delete them: that deletes the quest log. They're included in world backups and exports; see [Where the Data Lives](Where-the-Data-Lives).

**A player can't delete a quest, objective, note or image.**
Players can delete only what they added themselves, unless the GM turns on *Players can delete anything* in [Settings](Settings).

**A quest giver or place doesn't open in Familiar Faces & Places.**
It needs an NPC, place or faction with that name that the user can see there; factions need Familiar Faces & Places 1.2.0 or later. See [Works with Familiar Faces & Places](Works-with-Familiar-Faces-and-Places).

**The API isn't there in my module's `ready` hook.**
The API is set at the end of the module's own `ready` hook. Look it up when you need it; see [API](API#from-another-module).

Still stuck? [Open an issue](https://github.com/dxcufgb/FoundryVTT-quest-log/issues).
