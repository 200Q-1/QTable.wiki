If you are using CustomModelData or similar, you will need to set the item's position and rotation.

# 1.Template Settings
Create position and rotation templates.

* Create an arbitrary `.mcfunction` and add it to `YourDataPack\data\qrafting_table\tags\functions\displays.json`.
* Enter the following command in `.mcfunction`.
```mcfunction
execute if data entity @s {HandItems:[{id:"minecraft:ITEMNAME"}]} run data modify entity @s Tags[] set value TEMPLATE
```
| Input area | Description |
| - | - |
| `ITEMNAME`| Name of the registered item. | 
| `TEMPLATE` | Template Name. |

<details>
<summary>Default template list</summary>
<br>

`QT_block`Solid blocks and half blocks  
`QT_stairs`Stairs and fences  
`QT_thin_block`Pressure plate, carpets and trapdoors  
`QT_bed`  
`QT_button`  
`QT_skull`  
`QT_banner`  
`QT_item`Normal items  
`QT_handheld`Tools  
`QT_handheld_rod`fishing rods  
`QT_end_rod`  
`QT_dragon_head`  
`QT_bow`  
`QT_shield`  
`QT_trident`  
`QT_spyglass`  
`QT_pointed_dripstone`  
`QT_lightning_rod`  
`QT_big_dripleaf`  
`QT_small_dripleaf`  
`QT_spore_blossom`  

</details>

---
<br>

# 2.Position
Sets the display position of the template.

* Create an arbitrary `.mcfunction` and add it to `YourDataPack\data\qrafting_table\tags\functions\positions.json`.
* Enter the following command in `.mcfunction`.
```mcfunction
execute if entity @s[tag=TEMPLATE] positioned ^ ^ ^ run function qrafting_table:position
```
| Input area | Description |
| - | - |
| `TEMPLATE` | Template Name. |
| `^ ^ ^` | Location from center of slot.(Must be at least 0.1 away from the center.) |

---
<br>

# 3.Rotation
Sets the display rotation of the template.

* Create an arbitrary `.mcfunction` and add it to `YourDataPack\data\qrafting_table\tags\functions\poses.json`.
* Enter the following command in `.mcfunction`.

```mcfunction
data merge entity @s[tag=TEMPLATE] {Pose:{RightArm:[0.0f,0.0f,0.0f]}}
```
| Input area | Description |
| - | - |
| `TEMPLATE` | Template Name. | 
| `RightArm` | You can also use `Head`. |
| `0.0f,0.0f,0.0f` | rotation. |

---