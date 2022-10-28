# List:
- [Meta variables](#Meta-variables)
- [Conditions](#Conditions)
- [Passive triggers](#Passive-triggers)
- [Spell effects](#Spell-effects)



---
## Meta variables:

| **Variable** | **Description** |
|--------------|-----------------|
| `meta_keys` | Can be set. |
| `meta_quirk` | Color coded, full name. |
| `meta_quirk_tier_[1,2,3]` | |
| `meta_quirk_internal` | Internal name. |
| `meta_quirk_lowercase` | Lowercased internal name. |
| `meta_quirk_refund_name` | Refund quirk name. |
| `meta_quirk_refund_tier2` | Refund quirk tier 2 status. |
| `meta_quirk_refund_tier3` | Refund quirk tier 2 status. |
| `meta_rpranks` | Formats a string of rp groups the target inherits in format `&6Group&e, `. This is used in the Crate system to display which groups the player will lose when they roll. |
| `meta_dailybonus_cooldown` | |
| `meta_active_tag` | Gives the name of the active tag of a player. |
| `meta_tag_(tagNameLowercase)` | Returns what the tag display name looks like. |
| `meta_quirkskin[_chroma]_active[_formal](_<quirk>)(_<quirkSkin>)[_<chroma>]` | Automatically created for every quirk skin and its chromas. If `_chroma` modifier is specified, `_<chroma>` parameter must be specified at the end. If `_formal` modifier is specified, the returned value will be the formal name, otherwise, it will be the internal name. |



---
## Conditions:

| **Condition**               | **Description**                                                                                              |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| `placeholder %placeholder%` | Returns `true`/`false` or `yes`/`no`. Use `placeholder %placeholder%:value__with__spaces` to check equality. |
| `hascosmetic (cosmetic)` ||
| `hastagg (tag)` ||
| `hasquirkskin (quirk;skin)[;chroma]` ||
| `abilitymodeactive` ||


---
## Passive triggers:

* `abilitymode`


---
## Spell effects:

### Arm Animation effect:
* **Name:** `hurt`
* **Description:** Default entity hurt animation without sounds.

### Arm Animation effect:
* **Name:** `armanimation`
* **Description:** This type of effect can only be played if it's not running already. The duration of it is 5 ticks.
* **Effect properties:**

| **Option**  | **Description**                         | **Type**  | **Default value** |
|-------------|-----------------------------------------|-----------|-------------------|
| `broadcast` | Whether to play the effect to everyone. | `boolean` | `true`            |
| `offhand`   |                                         | `boolean` | `false`           |
