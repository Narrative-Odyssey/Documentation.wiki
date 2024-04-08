```yml
spell-class: "com.jasperlorelai.PotionEffectQueueSpell"
```



# [`targeting` cast argument values](https://github.com/TheComputerGeek2/MagicSpells/wiki/Cast-arguments#targeting):

Extends from [Targeted Spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Instant-Spell).

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

There's a difference between the **running** effect and a **queued** one. Running effects are what you're familiar with from vanilla, the effects are currently active. To modify running effects you can use commands, the MS PotionEffect spell, etc. If you want to stack potion effects use this spell. If the applied potion from this spell is stronger in **power** than the running effect, they will swap. In the queue potions of a type will always sort from strongest to weakest in power. If the power of the applied potion is equal, the durations will merge.



# Configuration:

| Option | Description | Type |
|:-------|:------------|:----:|
| `remove` | Removes potions of the listed types. If just the type is listed, it'll remove the running potion (`remove: ["speed"]`). If you list it as `(type):*`, it'll remove running and queued potions (`remove: ["speed:*"]`). If you "list" the "*" character (`remove: ["*"]`), it will remove all potion types. | String List |
| `potion-effects` | List of [potion effect](#potion-effect) sections. | Config List |


### Potion Effect:

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `type` |  | [Potion Type](https://github.com/TheComputerGeek2/MagicSpells/wiki/Other-Data-Types#potion-effect-type) |  |
| `duration` | Server ticks | Integer | `10` |
| `strength` |  | Integer | `0` |
| `ambient` |  | Boolean | `false` |
| `hidden` |  | Boolean | `true` |
| `icon` |  | Boolean | `false` |
| `override` | Clear queue of the same type before applying. | Boolean | `false` |



# Example:

```yml
potion_effect_queue:
  spell-class: "com.jasperlorelai.PotionEffectQueueSpell"
  helper-spell: true
  potion-effects:
    # Flow style section
    - {type: speed, duration: 100, strength: 4, ambient: false, hidden: false, icon: true, override: false}
    # Block style section
    - type: speed
      duration: 100
      strength: 4
      ambient: false
      hidden: false
      icon: true
      override: false
```