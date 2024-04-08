```yml
spell-class: "com.jasperlorelai.FakeExplodeSpell"
```



# [`targeting` cast argument values](https://github.com/TheComputerGeek2/MagicSpells/wiki/Cast-arguments#targeting):

Extends from [Targeted Spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Instant-Spell).

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Configuration:

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `repair-delay` |  | Integer | `100` |
| `explosion-size` |  | Float | `1` |
| `cast-on-caster` |  | Boolean | `false` |
| `falling-block-chance` |  | Integer | `100` |
| `falling-blocks` | Picks a random block material from the list instead of using the blocks from the environment. | String List |  |
