# Custom Spells:
- [Damage Manager Spell](#Damage-Manager-Spell)
- [Fake Explode Spell](#Fake-Explode-Spell)
- [Change Hitbox Spell](#Change-Hitbox-Spell)
- [Modify Buff Duration Spell](#Modify-Buff-Duration-Spell)
- [Damage Record Spell](#Damage-Record-Spell)
- [Buff Haste Spell](#Buff-Haste-Spell)
- [Equation Target Spell](#Equation-Target-Spell)
- [Change Hitbox Spell](#Change-Hitbox-Spell)
- [Potion Effect Queue Spell](#Potion-Effect-Queue-Spell)
- [Absorption Spell](#Absorption-Spell)



---
## Damage Manager Spell:

* Package: `com.jasperlorelai.DamageManagerSpell`
* Extends: `Spell`
* Spell properties:

| **Option**         | **Type**      | **Default Value** |
|--------------------|---------------|-------------------|
| `ignore-cancelled` | `boolean`     | `false`           |
| `player-only`      | `boolean`     | `true`            |
| `causes`           | `string list` |                   |
| `multiplier`       | `double`      | `1`               |
| `cancel`           | `boolean`     | `false`           |



---
## Fake Explode Spell:

* Package: `com.jasperlorelai.FakeExplodeSpell`
* Extends: `Targeted Location`
* Spell properties:

| **Option**             | **Description** | **Type**      | **Default Value** |
|------------------------|-----------------|---------------|-------------------|
| `repair-delay`         |                 | `integer`     | `100`             |
| `explosion-size`       |                 | `float`       | `1`               |
| `cast-on-caster`       |                 | `boolean`     | `false`           |
| `falling-block-chance` |                 | `integer`     | `100`             |
| `falling-blocks`       | Picks a random block material from the list instead of using the blocks from the environment. | `string list` ||



---
## Change Hitbox Spell:

* Package: `com.jasperlorelai.ChangeHitboxSpell`
* Extends: `Buff`
* Spell properties:

[Entity data]: https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#entity-data-configuration

| **Option**             | **Description**                                               | **Type** |
|------------------------|---------------------------------------------------------------|----------|
| `entity`               | Follows [MagicSpells entity data configuration][Entity Data]. | `map`    |



---
## Modify Buff Duration Spell:

* Package: `com.jasperlorelai.ModifyBuffDurationSpell`
* Extends: `Targeted Entity`
* Spell properties:

| **Option**   | **Description**                                                       | **Type**      |
|--------------|-----------------------------------------------------------------------|---------------|
| `spells`     | Spell filter.                                                         | `string list` |
| `seconds`    | Amount of seconds to remove from buff, applied before the multiplier. | `float`       |
| `multiplier` | A number to multiply the duration by.                                 | `float`       |



---
## Damage Record Spell:

* Package: `com.jasperlorelai.DamageRecordSpell`
* Extends: `Buff`
* Spell properties:

| **Option**         | **Description**                                                 | **Type**      | **Default Value** |
|--------------------|-----------------------------------------------------------------|---------------|-------------------|
| `spells`           |                                                                 | `string list` |                   |
| `ignore-cancelled` | Whether to record cancelled damage events.                      | `boolean`     | `false`           |
| `record-caster`    |                                                                 | `boolean`     | `false`           |
| `damage-causes`    | Damage cause allow list. Leave empty or undefined to allow all. | `string list` |                   |



---
## Buff Haste Spell:

* Package: `com.jasperlorelai.BuffHasteSpell`
* Extends: `Buff`
* Spell properties:

| **Option**         | **Description**                                | **Type**      |
|--------------------|------------------------------------------------|---------------|
| `spells`           |                                                | `string list` |
| `duration-mod-amt` | Percent of duration to multiply the buff with. |               |



---
## Equation Target Spell:

* Package: `com.jasperlorelai.EquationTargetSpell`
* Extends: `Instant`
* Spell properties:

| **Option**            | **Description**    | **Type**      | **Default Value** |
|-----------------------|--------------------|---------------|-------------------|
| `offset`              |                    | `string`      | `"0,0,0"`         |
| `relative offset`     |                    | `string`      | `"0,0,0"`         |
| `hit-radius`          |                    | `float`       | `1.5`             |
| `vertical-hit-radius` |                    | `float`       | `<hit-radius>`    |
| `can-target`          | Valid target list. | `string list` |                   |
| `spell-on-end`        | Spell casted at the end of the equation. If this is a targeted location spell, it will be casted at the end location. | `string` ||

Notes:
* `particles` and `particles2` don't actually define the count of particles of the effect, but the max amount of steps to take.
* Outer equation plays effects on the `special` effect position, while the inner play them on the `disabled` effect position.
There's also:
* `yawOffset` and `pitchOffset`.
* `xEquation`, `yEquation`, `zEquation`, `variable`, `particles`, `spell`.
* `x2Equation`, `y2Equation`, `z2Equation`, `variable2`, `particles2`, `spell2`.
* `orient`, `orientPitch`, `maxSteps`, `cycleMiniStep`.



---
## Change Hitbox Spell:

* Package: `com.jasperlorelai.PigeonDeliverySpell`
* Extends: `Instant`
* Spell properties:

| **Option**    | **Description**                                                       | **Type** |
|---------------|-----------------------------------------------------------------------|----------|
| `prize-spell` | Spell to cast when the pigeon reaches the player.                     | `string` |
| `cost`        | Money requirement to receive the delivery.                            | `double` |
| `item-name`   | Name of the prize item to be displayed to the player during delivery. | `string` |



---
## Potion Effect Queue Spell:

* ***NOTE:*** Valid potion effect types can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html).
* Description: There's a difference between the **running** effect and a **queued** one. Running effects are what you're familiar with from vanilla, the effects are currently active. To modify running effects you can use commands, the MS PotionEffect spell, etc. If you want to stack potion effects use this spell. If the applied potion from this spell is stronger in **power** than the running effect, they will swap. In the queue potions of a type will always sort from strongest to weakest in power. If the power of the applied potion is equal, the durations will merge.
* Package: `com.jasperlorelai.PotionEffectQueueSpell`
* Extends: `Targeted Entity`
* Spell properties:

| **Option** | **Description** | **Type** |
|------------|-----------------|----------|
| `remove` | Removes potions of the listed types. If just the type is listed, it'll remove the running potion (`remove: ["speed"]`). If you list it as `(type):*`, it'll remove running and queued potions (`remove: ["speed:*"]`). If you "list" the "*" character (`remove: ["*"]`), it will remove all potion types. | `string list` |
| `potion-effects` | Keys of the section should be potion types. The value should follow [potion effect](#potion-effect) section. | `config section` |

### Potion Effect:

| **Option**       | **Description**                               | **Type**  | **Default value** |
|------------------|-----------------------------------------------|-----------|-------------------|
| `duration`       | Server ticks.                                 | `integer` | `10`              |
| `strength`       |                                               | `integer` | `0`               |
| `ambient`        |                                               | `boolean` | `false`           |
| `hidden`         |                                               | `boolean` | `true`            |
| `icon`           |                                               | `boolean` | `false`           |
| `override`       | Clear queue of the same type before applying. | `boolean` | `false`           |
| `power-duration` |                                               | `boolean` | `false`           |
| `power-strength` |                                               | `boolean` | `false`           |



---
## Absorption Spell:

* **NOTE:** When active, this spell will override other absorption health.
* Description: The summed amounts of all buffs of this class will be set as the absorption health of the target. Each spell keeps track of its current amount and is destroyed in the order it was applied in.
* Package: `com.jasperlorelai.AbsorptionSpell`
* Extends: `Buff`
* Spell properties:

| **Option**             | **Type**  | **Default value** |
|------------------------|-----------|-------------------|
| `amount`               | `double`  |                   |
| `power-affects-amount` | `boolean` | `true`            |
