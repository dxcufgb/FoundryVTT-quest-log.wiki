# Settings

| Setting | Scope | Default | What it does |
|---|---|---|---|
| Announce quest changes | World | On | Notification to everyone when a quest is added, revealed, completed, failed or reopened or a hidden part of it is revealed, a quest reward is added, revealed, used, used up, marked claimed or made active again, or a note is added or revealed. |
| Offer quest rewards on completion | World | On | When a quest with a reward is completed, the GM is asked whether to add it to the Quest Rewards. |
| Party size for "one each" rewards | World | Players with a character | How many characters a [*Per character*](Quest-Rewards#one-each) reward counts: *Players with a character* (players with a character assigned, online or not), *Players logged in now* (falls back to players with a character when none are logged in) or *Fixed number*. |
| Fixed party size | World | 4 | The party size when the setting above is *Fixed number* (1 to 12). |
| Players can delete anything | World | Off | Off: players delete only their own quests, objectives, notes and images. |
| Import quests from adventures | World | On | Adds the quests, quest rewards and notes stored in an adventure to the quest log (hidden) when a GM imports it. It is also where the Quest Log rows of the adventure's import window start out; see [Adventures That Bring Quests](Adventures-That-Bring-Quests#choosing-what-to-import). |
| Image folder | World | *(empty)* | Where uploads go, relative to the data folder. Empty: `worlds/<world>/quest-log`. |
| Right-click menu for selected text | Client | On | Turns the selected-text menu on or off for you. |

## Notifications

**Notifications** when someone adds, reveals, completes, fails or reopens a quest, when a quest reward is added, revealed, used, used up, marked claimed or made active again, and when a note is added or revealed (setting *Announce quest changes*).

## Delete all quests

**Delete all quests** (GM only, a button at the top of the module's settings): deletes every quest in the log, hidden ones included (tick *Also delete all … quest rewards* / *Also delete all … notes in the Notes view* to empty the Quest Rewards / the Notes too). You have to type `DELETE` to confirm, and the dialog has a button to export the log first. It can't be undone; uploaded image files stay in the image folder. It's only in the settings, not in the Quest Log tab, so the log can't be wiped by a stray click.
