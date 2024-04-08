```yml
spell-class: "com.jasperlorelai.ModifyBuffDurationSpell"
```



# [`targeting` cast argument values](https://github.com/TheComputerGeek2/MagicSpells/wiki/Cast-arguments#targeting):

Extends from [Targeted Spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Instant-Spell).

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Configuration:

* This spell supports [Spell Filter](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Filter#config) options and [expressions](https://github.com/TheComputerGeek2/MagicSpells/wiki/Expression#function).

| Option | Description | Type |
|:-------|:------------|:----:|
| `seconds` | Amount of seconds to remove from buff, applied before the multiplier. | Float |
| `multiplier` | A number to multiply the duration by. | Float |
