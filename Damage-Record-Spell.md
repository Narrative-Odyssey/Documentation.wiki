```yml
spell-class: "com.jasperlorelai.DamageRecordSpell"
```

Extends from [Buff Spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Buff-Spell).

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `variable-value` | Variable to store the rrecorded damage to. | String |  |
| `ignore-cancelled` | Whether to record cancelled damage events. | Boolean | `false` |
| `record-caster` |  | Boolean | `false` |
| `damage-causes` | Damage cause allow list. Leave empty or undefined to allow all. | String List |  |
