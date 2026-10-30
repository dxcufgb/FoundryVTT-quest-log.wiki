# Where the data lives

Quests, quest rewards and notes are stored in the flags of two journal entries that the module creates the first time a GM joins:

- *Quest Log (module data, shared)*, owned by everyone,
- *Quest Log (module data, GM only)* for hidden quests, rewards and notes.

Both are hidden from the Journal sidebar. Don't delete them: that deletes the quest log. They're ordinary world documents, so they're included in world backups and exports. Uploaded images are ordinary files in the image folder.

Every change is saved as a small update of just the part that changed, so several people can edit the log at the same time without overwriting each other. Each use of a reward, and each image on a note, is saved as its own entry for the same reason.

Read and change the log through the [API](API), not the flags; see [API](API#from-another-module).
