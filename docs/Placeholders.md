---
order: 10
---

# Placeholders

List of PlaceholderAPI placeholders

- `%aurora_quests_tracked%` - The progress line of the player's tracked task, e.g. `✖ Mine 100 ore 12/100`. Empty if the player has no unfinished task or has turned tracking off. See [Quest tracking](<Quest tracking.md>).
- `%aurora_quests_tracking%` - `true` if the player has quest tracking turned on, `false` if they turned it off with `/quests track off`.
- `%aurora_quests_total_completed%` - The total completed quest count from all pools.
- `%aurora_quests_total_completed_raw%` - The total completed quest count from all pools. without number formatting.
- `%aurora_quests_[pool]_level%` - Current level of the player in the given quest pool.
- `%aurora_quests_[pool]_level_raw%` - Current level of the player in the given quest pool. This will always be a non-formatted number.
- `%aurora_quests_[pool]_level_roman%` - The player's Current level in the given quest pool using roman numerals.
- `%aurora_quests_[pool]_count%` - The total amount of quests the player has ever completed in the quest pool.
- `%aurora_quests_[pool]_count_raw%` - Same as above, but with a non-formatted number value.
- `%aurora_quests_[pool]_current_count%` - Number of total quests in the quest pool the player currently have. For global quest pools, this will be the total number of quests.
- `%aurora_quests_[pool]_current_completed%` - Number of how many quests are completed from the above.
- `%aurora_quests_[pool]_countdown%` - The time remaining before the next quest roll.
- `%aurora_quests_[pool]_countdown_long%` - The time remaining before the next quest roll in a long format.