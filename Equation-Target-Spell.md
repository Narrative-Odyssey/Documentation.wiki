```yml
spell-class: "com.jasperlorelai.EquationTargetSpell"
```

Extends from [Instant Spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Instant-Spell).

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `offset` |  | String | `"0,0,0"` |
| `relative-offset` |  | String | `"0,0,0"` |
| `hit-radius` |  | Float | `1.5` |
| `vertical-hit-radius` |  | Float | `<hit-radius>` |
| `can-target` | Valid target list. | String List |  |
| `spell-on-end` | Spell casted at the end of the equation. If this is a targeted location spell, it will be casted at the end location. | String |  |

### Notes:

* `particles` and `particles2` don't actually define the count of particles of the effect, but the max number of steps to take.
* Outer equation plays effects on the `special` effect position, while the inner play them on the `disabled` effect position.
* There's also:
  - `yawOffset` and `pitchOffset`.
  - `xEquation`, `yEquation`, `zEquation`, `variable`, `particles`, `spell`.
  - `x2Equation`, `y2Equation`, `z2Equation`, `variable2`, `particles2`, `spell2`.
  - `orient`, `orientPitch`, `maxSteps`, `cycleMiniStep`.
