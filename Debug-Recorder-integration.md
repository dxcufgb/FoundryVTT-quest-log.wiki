# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. When Dxcufgb's Debug Recorder is installed and the GM is recording, Quest Log adds its state and a trail of its main actions to the recording. Without the recorder nothing changes. It never includes quest titles, objectives, notes, clues, reward names, tags, NPC or user names, search text, image paths, URLs or any ids.

**Snapshot**

- **The export format**
- **This client:** GM, responsible GM, can upload files, whether a GM is online
- **Stores:** both store journals present, how many per kind
- **Quests:** by status and type; hidden quests; quests with hidden fields; quests with the old single-text location; parts and hidden parts per kind; auto-added NPCs; category tags still to convert
- **Rewards:** by status; hidden; unlimited; "one each"; linked to a quest; party size
- **Party notes:** total, hidden, pinned, about a quest
- **The tab:** its view, whether a search or tag filter is active, collapsed groups, open windows
- **Image uploads** still waiting for the GM
- **Familiar Faces & Places:** whether it's active, and its version
- **Errors caught,** by code

All counts are what this client can see.

**Breadcrumbs:** `module.ready`, `app.render`, `capture.open`, `capture.add`, `capture.notReady`, `quest.status`, `reward.use`, `store.update`, `image.upload`, `socket.relay.send`, `socket.relay.receive`, `socket.relay.timeout`, `transfer.import`, `adventure.import`, `migration.consolidateStores`, `migration.categoryTags`, `sheet.renderFailed`, `error.caught`

`sheet.renderFailed` is left when a quest window fails to render. It says which form it was (create, edit or view), whether a GM rendered it, and what the template's top level parsed into: how many elements, each one's tag and first class (only this module's own markup), and the length of the HTML. It also counts as the error code `sheet.render`.
