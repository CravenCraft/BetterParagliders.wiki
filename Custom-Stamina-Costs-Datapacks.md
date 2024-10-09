# Why Datapacks?

Out of the box this mod should support _most_ modded weapons to a certain degree of balance, but there will always be cases where certain modded equipment just doesn't play nice or the player wants to have full control of **exactly** how much stamina is drained from each weapon, bow, crossbow, and shield.

Well, that's entirely possible with the help of datapacks! 

# Datapack Structure
Works just like any other datapack structure. Simply create a folder with the namespace of the mod, then include a **subfolder** with the name **stamina_cost**. Inside this subfolder should be one single **json** file that will contain all of the items you want to override for the given mod, but multiple can be added if you want to break things up and better organize everything. 

## Example of Datapack Structure
```
---> DatapackName
   ---> data
      ---> <mod_name_space>
         ---> stamina_cost
            ---> stamina_cost_item_overrides.json
```


# Required Fields
An array should be created within the json file that contains json objects for each item that you want to have stamina overrides for. Below is a short list of all the required fields for each object within the array as well as an example of the default datapack that is included within the mod.
* **type** - A **String** value that can be either **melee_weapon**, **ranged_weapon**, or **shield**.
* **name** - A **String** value that will be the name of the item to be added. This is the name that can be found when tooltips are enabled.
* **stamina_cost** - An **Integer** value that can be any positive value (ex., 0, 5, 10).

# Example
```
[
  {
    "type": "ranged_weapon",
    "name": "bow",
    "stamina_cost": 10
  },
  {
    "type": "ranged_weapon",
    "name": "crossbow",
    "stamina_cost": 12
  },
  {
    "type": "shield",
    "name": "shield",
    "stamina_cost": 10
  }
]
```

## Example Datapack
Attached below is an example datapack that contains examples of multiple items using all 3 different **types** as a frame of reference for how
everything should be structured. This datapack will contain examples that modify both Vanilla items and items from the [Simply Swords](https://www.curseforge.com/minecraft/mc-mods/simply-swords) mod.

> **TODO**: Rework the datapack to work with the new datapack structure introduced in **V0.6.0**

# Note On Stamina Cost
The **stamina_cost** field is pretty sensitive. So, stick with lower values and play around to see what levels work best for your weapons. As a frame of reference, an **iron sword** drains about **18** stamina per swing.