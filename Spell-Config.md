## Quirk skins:

This documents how to make main spells be recast. These main spells need to have the property `quirk-skins`. This is a configuration section with quirks as keys. The quirks need to have their quirk skins as keys. The quirk skins need to have a list of chromas in a list, even the Default one.

Here's the example Jet (Smoke) has.

```yml
quirk-skins:
    Jet:
        Smoke: [Default]
```

And here's the example Decay (DeepBlue) has. The Default chroma is still required.

```yml
quirk-skins:
    Decay:
        SnowdownShowdown: [Default, DeepBlue]
```



---
## Ability masks:

Ability masks can have a `value` (item amount) and a `state` (Custom Model Data from [Ability Items](https://github.com/MHAProdigy/MHAProdigy/wiki/Resource-pack#ability-models)).

The value of a mask will automatically be rounded to an int and clamped to the interval `[1, 127]` (because the item amount cannot exceed that interval for the time being). Further in this document, the **poly** state will refer to polychromatic (colored texture), while **mono** will refer to monochromatic (the gray texture, firstly only used for abilities on cooldown).

By default, all default spells have:
1. A cooldown mask that is only displayed if the spell IS on cooldown, with the mono state and a value of the cooldown.
2. A default state without conditions that has the poly state and a value of 1.

### Overriding:
Ability masks are only available on items that are abilities and displayed in Ability Mode. The default ability masks can be overridden by the `ability-masks` property.

`ability-masks` contains a list of named **steps** containing the mask data. The name doesn't matter.
```yml
ability-masks:
    0: # Name
        modifiers: []
        value: "1"
        state: "poly"
        action: "stop"
```
On the interval for ability masks, which is 20 ticks, the ability goes through each step **step** to configure the mask for that step. Above is displayed the default value for a step if they are not defined.

On each step, the `modifiers` are checked if defined. If they fail, the step is skipped. If they pass, the `value` and `state` properties are used to configure the value of the mask. After the value gets configured, the ability stops going through the ability mask steps if the `action` is set to `stop`. Otherwise, if you wish to configure only one part of a value on one step, like `value`, and another, like `state` on separate steps without exiting the iterator, you can utilise the `continue` action instead.

#### Properties:
`modifiers`: These still support the NOT operator (`!` before condition) and must have a modifier action, though only `require` and `deny` work.
`value` can be:
- an **integer** _(default, with value `1`)_
- a **spell name** - in which case the cooldown is used as value
- a **variable name**
`state` can be:
- `poly` - polychromatic (colored texture) _(default)_
- `mono` - monochromatic (grayed texture)
`action` can be:
- `stop` - stops processing further steps _(default)_
- `continue`
