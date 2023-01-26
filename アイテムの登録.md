# 登録
カスタムアイテムなどを素材にする場合は、アイテム名を登録する必要があります。

* 任意の`.mcfunction`を作成して`YourDataPack\data\qrafting_table\tags\functions\items.json`に追加します。

```json
{
    "values": [
        functionの場所
    ]
}
```

* `.mcfunction`に以下のコマンドを入力します。
```mcfunction
execute if data entity @s {HandItems:[{id:ID,tag:{NBT}}]} run tag @e[tag=QT_Target,distance=..0.001,limit=1] add 名前
```
`ID`アイテムID  
`NBT`カスタムアイテムを識別するためのデータタグ  
`名前`任意の名前

バニラのアイテムは`QT_stone`のように登録されています。  
カスタムアイテムをバニラのレシピに使用したくないときは`remove 名前`でタグを削除してください。

---
<br>

# グルーピング
アイテムをグルーピングして異なるアイテムを同じ素材として扱うこともできます。
<br>

* 任意の`.mcfunction`を作成して`YourDataPack\data\qrafting_table\tags\functions\item_tags.json`に追加します。
* `.mcfunction`に以下のコマンドを入力します。

```mcfunction
tag @s[tag=名前] add グループ名
```

`名前`登録したアイテム名  
`グループ名`任意のグループ名  
<br>

<details>
<summary>デフォルトで以下のグループがあります。</summary>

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