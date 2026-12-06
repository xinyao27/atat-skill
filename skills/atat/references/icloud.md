## `atat icloud` — Clipboard sync with iCloud

```sh
atat icloud status
atat icloud sync
```

Syncs Clipboard History and Favorites with the user's other Macs through their iCloud, in
this process, without the app. It follows AtAt's **Sync with iCloud** switch in Settings →
General and never changes it or any other setting. Turning that switch on is the step that
needs a plan; while it is on, this command works. AtAt and this command never sync at the
same moment: the second one reports `busy`.

`status` reads what this Mac recorded, never contacts iCloud and never creates a file:

```json
{"version": 1, "enabled": true, "clipboard": {"hasJoined": true, "syncedItems": 182,
 "pendingDeletions": 0, "isPausedByUserDeletion": false, "localOnlyItems": 0,
 "lastChangedAt": "2026-10-14T08:00:00Z"}}
```

`enabled` is the switch. `issue`, when present, is why sync is stopped (the codes below).
`sync` runs one round and prints `{"version", "seconds", "clipboard"}`, where `clipboard`
counts what moved (`uploadedItems`, `downloadedItems`, `mergedItems`, `deletedInCloud`,
`deletedHere`, `localOnlyItems` too large for iCloud, …). Run it once when the user wants the
other Macs to have what they just copied, not in a loop: AtAt already syncs on its own.

A failure prints `{"version", "error": {"code", "message", "detail"?}}` on stderr and exits 1.
`syncOff`: Sync with iCloud is off — tell the user; only they turn it on. `noAccount`,
`restricted`, `cannotUseICloud`, `accountChanged` (turn the switch off and on to use the new
iCloud account), `quotaExceeded` and `pausedByUserDeletion` (the user chooses **Resync** in
AtAt Settings → General) need the user: report the `message`, do not retry. `busy`: AtAt is
syncing right now, which covers this round. `unavailable`: iCloud can't be reached for now;
try once more later. `retrying`: a passing problem stopped the round; try once more later. `paused`: the round stopped on something that waits for the user or the account — report the `message`. `cancelled`: Sync with iCloud was turned off while it ran. `failed`:
report the `message`. A successful round whose `clipboard.issue` is `needsUpdate` synced
everything except items another Mac saved with a newer AtAt: tell the user to update AtAt.
Never use `--resync` unless the user asks to upload this Mac's clipboard again after deleting
AtAt's data from iCloud.
