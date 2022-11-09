# List:
- [Meta variables](#Meta-variables)
- [Conditions](#Conditions)
- [Passive triggers](#Passive-triggers)
- [Spell effects](#Spell-effects)



---
## Meta variables:

| **Variable** | **Description** |
|--------------|-----------------|
| `meta_kit` | Color coded, full name. |
| `meta_kit_tier_[1,2,3]` | |
| `meta_kit_internal` | Internal name. |
| `meta_kit_lowercase` | Lowercased internal name. |
| `meta_kitskin[_chroma]_active[_formal](_<kit>)(_<kitSkin>)[_<chroma>]` | Automatically created for every kit skin and its chromas. If `_chroma` modifier is specified, `_<chroma>` parameter must be specified at the end. If `_formal` modifier is specified, the returned value will be the formal name, otherwise, it will be the internal name. |



---
## Conditions:

| **Condition**               | **Description**                                                                                              |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| `placeholder %placeholder%` | Returns `true`/`false` or `yes`/`no`. Use `placeholder %placeholder%:value__with__spaces` to check equality. |
| `haskitskin (kit;skin)[;chroma]` ||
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
