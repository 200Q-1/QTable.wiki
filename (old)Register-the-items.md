# Registration

If you want to use a custom item or other material, you must register the item name.

* Create an arbitrary `.mcfunction` and add it to `YourDataPack\data\qrafting_table\tags\functions\items.json`.
* Enter the following command in `.mcfunction`.
```mcfunction
execute if data entity @s {HandItems:[{id:ID,tag:{NBT}}]} run tag @e[tag=QT_Target,distance=..0.001,limit=1] add NAME
```
| Input area | Description |
| --- | --- |
| `ID` | Item id. |
| `NBT` | Data tags to identify custom items. |
| `NAME` | Any name. |

Vanilla items are registered as `QT_stone`.  
If you do not want to use a custom item in a vanilla recipe, use `remove NAME` to remove the tag.

---
<br>

# Grouping

You can also group items and treat different items as the same material.

* Create an arbitrary `.mcfunction` and add it to `YourDataPack\data\qrafting_table\tags\functions\item_tags.json`.
* Enter the following command in `.mcfunction`.

```mcfunction
tag @s[tag=NAME] add GROUPNAME
```
| Input area | Description |
| --- | --- |
| `NAME` | 登録したアイテム名 |
| GROUPNAME` | 任意のグループ名 |
<br>

<details>
<summary>Default group list</summary>

`QT_+acacia_logs`
`QT_+anvil`
`QT_+arrows`
`QT_+banners`
`QT_+beds`
`QT_+birch_logs`
`QT_+boats`
`QT_+buttons`
`QT_+carpets`
`QT_+carved_pumpkins`
`QT_+coals`
`QT_+crimson_stems`
`QT_+dark_oak_logs`
`QT_+doors`
`QT_+dyes`
`QT_fences`
`QT_+fishes`
`QT_+flowers`
`QT_+jungle_logs`
`QT_+leaves`
`QT_+lectern_books`
`QT_+logs`
`QT_+mangrove_logs`
`QT_+mushrooms`
`QT_+music_discs`
`QT_+oak_logs`
`QT_+planks`
`QT_+rails`
`QT_+sand`
`QT_+saplings`
`QT_+slabs`
`QT_+small_flowers`
`QT_+soul_fire_base_blocks`
`QT_+spruce_logs`
`QT_+stairs`
`QT_+stone_bricks`
`QT_+stone_tool_materials`
`QT_+tall_flowers`
`QT_+trapdoors`
`QT_+tulips`
`QT_+walls`
`QT_+warped_stems`
`QT_+wooden_buttons`
`QT_+wooden_doors`
`QT_+wooden_fences`
`QT_+wooden_pressure_plates`
`QT_+wooden_slabs`
`QT_+wooden_stairs`
`QT_+wooden_trapdoors`
`QT_+wool`

</details>
</details>