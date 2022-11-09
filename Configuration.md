# Modules:

List:
* [Nameplates](#Nameplates)
* [Custom Items](#Custom-Items)
* [Discord](#Discord)
* [Player Status (MOTD)](#Player-Status-motd)
* [Tags](#Tags)
* [Kit Skins](#Kit-Skins)
* [Kit Manager](#Kit-Manager)

Every configuration change requires a reload of the plugin ([[Commands]]). Any MagicSpells-related configuration also requires a MAgicSpells reload.



---
## Nameplates;

* **File name:** `nameplate.yml`
* Map of LP permission groups, and the prefix that should be assigned to them. Reverse key priority results in which prefix will be chosen, as long as the player is in the defined group.



---
## Custom Items:

* **File name:** `customItems.yml`
* Map of magic items and their custom properties.
* Current properties:
    - `isUndroppable` (boolean)
    - `isStatic` (boolean) - Makes the item frozen to the slot it was placed in - but it can be movable in creative mode.
```yml
# Example:
CustomItems:
    magicItemName:
        isUndroppable: true
        isStatic: true
```



---
## Discord:

* **File name:** `discord.yml`
* `token` - NEVER SHARE OR CHANGE.
* `restAPIURL`
* `linkURL`
* `jdaDebug`
* `channels` - map of channel names and their IDs. Current channel name keys are: `minecraft`, `staffChat` & `commandSpy`.



---
## Player Status (MOTD):

* **File name:** `playerStatus.yml`
* `line1` - Supports color codes and CMI's gradient color codes.
* `line2` - Same as above.



---
## Kit Skins:

* **File name:** `kitSkins.yml`
* Tree defining kit skins. Structure:
```yml
kitSkins:
    <Kit>:
        # Without chroma, this should be a string value, defining in-game name.
        <KitSkin>: "&6Name"
        # For chromas,. this should be a configuration section.
        <kitSkin>:
            # Skin's in-game name.
            name: "&6Name"
            # Map of kit skin names.
            chromas:
                <Chroma>: "&6In-game name"
```
To make main spells be recast, check out https://trello.com/c/f3tLFYlJ/27-quirk-skins.



---
## Kit Manager:

* **File name:** `kits.yml`
* `QuirkDuration` - Spell tag that should be set for all buff spells of a kit. All spells with this tag are cleansed from the player whenever their kit is modified.
* `kits` - Map of all kit components.
**A Kit Component:**
```
kits:
    Invisibility:
        item: white_stained_glass
        colorKit: "&b"
        colorColon: "&f"
        colorAbility: "&e"
        card: hwFIKUZK
        tier1a: "Activation"
        tier1b: "Warped Refraction"
        tier1c: "Unseen Strike"
        tier2: "Instant Dash"
        tier3: "Absolute Vanish"
```
* The key should be the internal name, formal cased, but it should be the shortened version (e.g. HHHC), with no spaces in between words.
* `profile` (int, no quotes) - This is only here so the kit roster list can be updated automatically. If no profile is defined, it won't list the kit there.
* `item` - Defines the material type for the kit's crate icon. Must be specified.
* `card` - The card ID from a public Trello board (preferably main board). It's optional if this kit is just being tested. If the link of this card is `https://trello.com/c/lycsMw6C/616-configuration`, then it's ID is `lycsMw6C`.
* `name` - Define the in-game name of the kit, with colors.
* `colorColon` - Defaults to `&f`.
* `unlisted` - Doesn't let users display the Trello card for this kit. It also doesn't include it in the Crate preview. This property is optimal for situations where a kit is only being tested.
* Here are the specific ability configurations where you define the ability name: `basic`, `extra`. `passive`, `tier1a`, `tier1b`, `tier1c`, `tier2` & `tier3`. If you don't define this name, it won't be given to the player in Ability Mode. The cast item format for it is `(kitLowcase)-(ability)` (example: `invisibility-basic`).
* Also note that most properties aren't necessary.
```
Copy:
    item: light_gray_stained_glass
    card: pPjOPvuY
```
