# Why Datapacks?

Out of the box this mod should support _most_ modded weapons to a certain degree of balance, but there will always be cases where certain modded equipment just doesn't play nice or the player wants to have full control of **exactly** how much stamina is drained from each weapon, bow, crossbow, and shield.

Well, that's entirely possible with the help of datapacks! 

# Required Fields
* **type** - A **String** value that can be either **melee_weapon**, **ranged_weapon**, or **shield**.
* **stamina_cost** - An **Integer** value that can be any positive value (ex., 0, 5, 10).

# Examples
```
{
  "type": "melee_weapon",
  "stamina_cost": 20
}
```
```
{
  "type": "ranged_weapon",
  "stamina_cost": 12
}
```
```
{
  "type": "shield",
  "stamina_cost": 15
}
```

## Example Datapack
Attached below is an example datapack that contains examples of multiple items using all 3 different **types** as a frame of reference for how
everything should be structured. This datapack will contain examples that modify both Vanilla items and items from the [Simply Swords](https://www.curseforge.com/minecraft/mc-mods/simply-swords) mod.

> [StaminaCostExampleDatapack.zip](https://github.com/CravenCraft/BetterParagliders/files/13924162/StaminaCostExampleDatapack.zip)

# Note On Stamina Cost
The **stamina_cost** field is pretty sensitive. So, stick with lower values and play around to see what levels work best for your weapons. As a frame of reference, an **iron sword** drains about **18** stamina per swing.