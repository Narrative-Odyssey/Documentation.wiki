| Placeholder | Description |
| ----------- | ----------- |
| `%cerberus_phoneowner%` | Checks if the held item has lore, and the first lore line includes a player name on position 7. This is static because of how smartphones were set up. It returns the name if the target's name is equal to it. **It's used to determine whether the target is the smartphone owner, as the name suggests.** |
| `%cerberus_sendas_<playername>_<message>%` | The `<playername>` parameter is optional and only works if the player is valid, otherwise the target is used. The used player is forced to send the specified message, which can include a `/` to be executed as a command. |
| `%cerberus_nameplategroup%` | Returns the highest nameplate group the target owns. The list goes from `donator` to all RP groups, to `owner`. This is used in the nameplate system to cast the spell for the appropriate group. |
| `%cerberus_quirk_(parameter)%` | Where parameters are `internal`, `lowcase` or `tier_(tier)`. |
| `%cerberus_dailybonus_(parameter)%` | Where parameters are `cooldown`, `days` and `passed`. |
| `%cerberus_lorecontains_(text)%` | Returns true if any line on the player's held item contains specified text. |
