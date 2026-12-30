---
order: 7
---

# Commands

List of the available commands

`<this>` means that the argument is required. `[this]` means that the argument is optional.

```
/quests
```

- Opens the main quest menu.
- Requires `aurora.quests.use` permission.

```
/quests track [on|off]
```

- Turns the [quest tracker](<Quest tracking.md>) on or off for yourself. Without an argument, it toggles it.
- The choice is saved per player.
- Requires `aurora.quests.use` permission.

```
/quests open <player> <quest pool id> [silent]
```

- Opens a quest pool menu for the specified quest pool.
- If the quest pool ID is `none`, the main quest menu will open.
- Requires `aurora.quests.admin.open` permission.
- if `silent` is provided and it is true, then there won't be any notifications sent.

```
/quests reroll <player> <quest pool id> [silent]
```

- Reroll quests for a specific quest pool for a player.
- If the quest pool ID is `none` or `all` , every timed random quest pool will be rerolled for the player.
- Requires `aurora.quests.admin.reroll`permission.
- if `silent` is provided and it is true, then there won't be any notifications sent.

```
/quests unlock <player> <quest pool id> <quest id> [silent]
```

- Unlock a locked quest for the player.
- Requires `aurora.quests.admin.unlock`permission.
- if `silent` is provided and it is true, then there won't be any notifications sent.

```
/quests complete <player> <quest pool id> <quest id> [silent]
```

- Complete the quest for the player.
- Requires `aurora.quests.admin.complete`permission.
- if `silent` is provided and it is true, then there won't be any notifications sent.

```
/quests reset <player> <quest pool id> [quest id] [silent]
```

- Reset quest progress for the player in the given pool.
- The quest id is optional and defaults to `all`, which resets every quest in the pool. Provide a specific quest id to reset just that one.
- Requires `aurora.quests.admin.reset` permission.
- if `silent` is provided and it is true, then there won't be any notifications sent.

```
/quests reload
```

- Reload all configurations.
- Requires `aurora.quests.admin.reload` permission.