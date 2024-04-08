```yml
spell-class: "com.jasperlorelai.AbsorptionSpell"
```

Extends from [Buff Spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Buff-Spell).



# Description:

When active, this spell will override other absorption health. The summed numbers of all buffs of this class will be set as the absorption health of the target. Each spell keeps track of its current amount and is destroyed in the order it was applied in.



# Configuration:

Supports [expressions](https://github.com/TheComputerGeek2/MagicSpells/wiki/Expression#function).

| Option | Type | Default |
|:-------|:----:|:-------:|
| `amount` | Double | `0` |
