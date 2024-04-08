```yml
spell-class: "com.jasperlorelai.DamageManagerSpell"
```

Extends from base [Spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Configuration) - cannot be sub-cast, but triggers like a PassiveSpell.

| Option | Type | Default |
|:-------|:----:|:-------:|
| `ignore-cancelled` | Boolea | `false` |
| `player-only` | Boolean | `true` |
| `causes` | [DamageCause](https://jd.papermc.io/paper/1.20/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html#enum-constant-summary) List |  |
| `multiplier` | Doubl | `1` |
| `cancel` | Boolean | `false` |
