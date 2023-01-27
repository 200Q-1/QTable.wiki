* Create an arbitrary `.mcfunction` and add it to `YourDataPack\data\qrafting_table\tags\functions\recipes.json`.

# Static Shaped Recipes
* Enter the following command in `.mcfunction`.
```mcfunction
execute if data entity @s {ArmorItems:[{tag:{air:EMPTYCOUNT}}]} if entity @e[tag=SLOTNUMBER,tag=ITEMNAME,distance=..0.625,limit=1] at @s run summon minecraft:item ~ ~1.3 ~ {Item:{ITEMDATA}}
```
| Input area | Description |
| --- | --- |
| `EMPTYCOUNT` | Number of empty slots. |
| `SLOTNUMBER` | Enter the position of the slot as `QT_1`. (the placement is the same as the numeric keypad.) |
| `ITEMNAME` | The name registered in [[ItemRegistration]] or the group name. |
| `ITEMDATA` | Finished items id and NBT. |

* To increase the number of items used, add `if entity @e[tag=SLOTNUMBER,tag=ITEMNAME,distance=. .0.625,limit=1]`.
<details>
<summary>Sample</summary>

```mcfunction
#Piston
execute if data entity @s {ArmorItems:[{tag:{air:0b}}]} if entity @e[tag=QT_1,tag=QT_+stone_tool_materials,distance=..0.625,limit=1] if entity @e[tag=QT_2,tag=QT_redstone,distance=..0.625,limit=1] if entity @e[tag=QT_3,tag=QT_+stone_tool_materials,distance=..0.625,limit=1] if entity @e[tag=QT_4,tag=QT_+stone_tool_materials,distance=..0.625,limit=1] if entity @e[tag=QT_5,tag=QT_iron_ingot,distance=..0.625,limit=1] if entity @e[tag=QT_6,tag=QT_+stone_tool_materials,distance=..0.625,limit=1] if entity @e[tag=QT_7,tag=QT_+planks,distance=..0.625,limit=1] if entity @e[tag=QT_8,tag=QT_+planks,distance=..0.625,limit=1] if entity @e[tag=QT_9,tag=QT_+planks,distance=..0.625,limit=1] at @s run summon minecraft:item ~ ~1.3 ~ {Item:{id:"piston",Count:1b}}

#Diamond PickAxe
execute if data entity @s {ArmorItems:[{tag:{air:4b}}]} if entity @e[tag=QT_2,tag=QT_stick,distance=..0.625,limit=1] if entity @e[tag=QT_5,tag=QT_stick,distance=..0.625,limit=1] if entity @e[tag=QT_7,tag=QT_diamond,distance=..0.625,limit=1] if entity @e[tag=QT_8,tag=QT_diamond,distance=..0.625,limit=1] if entity @e[tag=QT_9,tag=QT_diamond,distance=..0.625,limit=1] at @s run summon minecraft:item ~ ~1.3 ~ {Item:{id:"diamond_pickaxe",Count:1b}}
```
</details>

---
<br>

# Dynamic Shaped Recipes
* Enter the following command in `.mcfunction`.
```mcfunction
execute if data entity @s {ArmorItems:[{tag:{air:EMPTYCOUNT}}]} at @e[tag=ITEMNAME,distance=..0.625,limit=9] positioned MOVESLOT if entity @e[tag=ITEMNAME,distance=..0.001,limit=1] at @s run summon minecraft:item ~ ~1.3 ~ {Item:{ITEMDATA}}
```
| Input area | Description |
| --- | --- |
| `EMPTYCOUNT` | Number of empty slots. |
| `ITEMNAME` | The name registered in [[ItemRegistration]] or the group name. |
| `MOVESLOT` | Use `^ ^ ^ ^0.1875` to move a slot up and `^0.1875 ^ ^` to move it left. |
| `ITEMDATA` | Finished items id and NBT. |

* To increase the number of items used, add ``positioned MOVESLOT if entity @e[tag=ITEMNAME,distance=..0.001,limit=1]``.
<details>
<summary>Sample</summary>

```mcfunction
#Torch
execute if data entity @s {ArmorItems:[{tag:{air:7b}}]} at @e[tag=QT_stick,distance=..0.625,limit=9] positioned ^ ^ ^0.1875 if entity @e[tag=QT_+coals,distance=..0.001,limit=1] at @s run summon minecraft:item ~ ~1.3 ~ {Item:{id:"torch",Count:4b}}

#Stonecutter
execute if data entity @s {ArmorItems:[{tag:{air:5b}}]} at @e[tag=QT_stone,distance=..0.625,limit=9] positioned ^-0.1875 ^ ^ if entity @e[tag=QT_stone,distance=..0.001,limit=1] positioned ^-0.1875 ^ ^ if entity @e[tag=QT_stone,distance=..0.001,limit=1] positioned ^ ^ ^0.1875 positioned ^0.1875 ^ ^ if entity @e[tag=QT_iron_ingot,distance=..0.001,limit=1] at @s run summon minecraft:item ~ ~1.3 ~ {Item:{id:"stonecutter",Count:1b}}
```

</details>

---
<br>

# Shapeless Recipes
* Enter the following command in `.mcfunction`.
```mcfunction
execute if data entity @s {ArmorItems:[{tag:{air:EMPTYCOUNT}}]} if entity @e[tag=ITEMNAME,distance=..0.625,limit=9] at @s run summon minecraft:item ~ ~1.3 ~ {Item:{ITEMDATA}}
```
| Input area | Description |
| --- | --- |
| `EMPTYCOUNT` | Number of empty slots. |
| `ITEMNAME` | The name registered in [[ItemRegistration]] or the group name. |
| `ITEMDATA` | Finished items id and NBT. |

* To increase the number of items used, add ``if entity @e[tag=ITEMNAME,distance=..0.625,limit=9]``.

* To use the same item more than once, enter the following command.
```mcfunction
execute store result entity @s ArmorItems[0].tag.COUNTNAME byte 1 if entity @e[tag=ITEMNAME,distance=..0.625,limit=9]
execute if data entity @s {ArmorItems:[{tag:{air:EMPTYCOUNT,COUNTNAME:ITEMCOUNT}}]} if entity @e[tag=ITEMNAME,distance=..0.625,limit=9] at @s run summon minecraft:item ~ ~1.3 ~ {Item:{ITEMDATA}}
```
| Input area | Description |
| --- | --- |
| `COUNTNAME` | The name of the item to be counted, which may be different from ITEMNAME. |
| `ITEMCOUNT` | Enter the number of items for multiple use. |

<details>
<summary>Sample</summary>

```mcfunction
#Fire Charge
execute if data entity @s {ArmorItems:[{tag:{air:6b}}]} if entity @e[tag=QT_+coals,distance=..0.625,limit=9] if entity @e[tag=QT_gunpowder,distance=..0.625,limit=9] if entity @e[tag=QT_blaze_powder,distance=..0.625,limit=9] at @s run summon minecraft:item ~ ~1.3 ~ {Item:{id:"fire_charge",Count:3b}}

#White Concrete Powder
execute store result entity @s ArmorItems[0].tag.sand byte 1 if entity @e[tag=QT_sand,distance=..0.625,limit=9]
execute store result entity @s ArmorItems[0].tag.gravel byte 1 if entity @e[tag=QT_gravel,distance=..0.625,limit=9]

execute if data entity @s {ArmorItems:[{tag:{air:0b,sand:4b,gravel:4b}}]} if entity @e[tag=QT_white_dye,distance=..0.625,limit=9] at @s run summon minecraft:item ~ ~1.3 ~ {Item:{id:"white_concrete_powder",Count:8b}}
```

</details>
</details>