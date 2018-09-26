# [How-to] Create a classic GEN1 pokecube-mobs.jar
***
## Stepp1 customize jar data.
1. open your **"pokecube-mobs.jar"** with [7zip](https://www.7-zip.org/)
2. Navigate to **_`"/assets"`_** folder
3. Delete the **_`pokecube_mno`_** folder
4. Navigate to **_`"/assets/pokecube_mobs"`_** folder
5. Delete all the **_`gen_2 - gen_7`_** and the **_`entity`_** folder
6. Now open the **_`gen_1`_** Folder and manually delete below pokemobs from 

* **_`entity/models`_** folder
* **_`entity/textures`_** folder
* **_`entity_icon`_** folder

```diff
- umbreon
- crobat
- blissey
- sylveon
- scizor
- hitmontop
- kingdra
- porygon2
- pichu
- porygonz
- mimejr
- politoed
- tangrowth
- slowking
- scizormega
- munchlax
- rhyperior
- lickilicky
- tyrogue
- glaceon
- espeon
- magnezone
- elekid
- happiny
- leafeon
- electivire
- steelixmega
- magmortar
- bellossom
- smoochum
- cleffa
- magby
- igglybuff
- steelix
```

## Stepp2 customize jar json/XML.
U can use [Notepad++](https://notepad-plus-plus.org/) for windwos or [Geany](https://www.geany.org/) for linux
to edit the .json files.

1. Navigate to **_`"/assets/pokecube_mobs/database/pokemobs"`_** folder
2. Extract the 4 .json files to a folder
3. Open the 4 .json files stepp by stepp and search for "Mew" Ctrl+F and delete all entries below Mew
4. In the file **pokemobs_interacts.json** search for the pokemobs we removed above and delete the evolution entries (not all exists delete only that u can find)
5. Save all files and replace the original that we extracded by stepp 2 (simple drag and dropp to the archive)
6. Navigate to **_`"/assets/pokecube_adventures/database"`_** folder
7. Extract the **trainers.xml** file to a folder and open it
8. Replace the pokemobs as desired or with the example below for every trainer listed
9. Save and replace the original

```diff
+ <POKEMON>pidgey,rattata,pikachu</POKEMON>
+ <Spawn types="all" rate="0.05"/>
```

## Stepp3 Clean configs before run mc server
If u never uses pokecube before u can skip this stepp.

1. Navigate to **_`"/UMINECRAFTSERVER/"`_**
2. Delete the **_`pokecube_ml`_** folder
3. Navigate to **_`"/UMINECRAFTSERVER/configs"`_**
4. Delete the **_`pokecube`_** folder

## Stepp4 IMPORTANT STUFF Existing world
If u create a new world u can skip this stepp.

1. Navigate to **_`"/UMINECRAFTSERVER/UWORLD/data"`_**
2. Delete the **_`ID`_** folder which contains the pokecube saves
3. Navigate to **_`"/UMINECRAFTSERVER/UWORLD/playerdata"`_**
4. Delete the **_`ID`_** u Save
5. If u join the world use this command!!! it deletes existing trainers with wrong NBT data (if one of this dudes start a battle before use the command everything crash ^^)

```diff
/kill @e[type=!minecraft:player,type=!minecraft:armor_stand,type=!minecraft:item_frame]
```
## Finish :-)
Enjoy a classic pokecube without pokemobs like LickyLicky <- wtf is this ^^ The reason for this adjustment is that I only like the first 150 pokemobs and pokemob 151 because that's Thutmose

grezz skywalker

## Bugs and To do list

* [BUG] After u choose the start pokemob u earn every catch archivement for the none existing pokemobs (Happy 850 Popups for a while rofl)
* [BUG] An entry appears in the console
```diff
-WARNING: Error with a recipe, Error for: output: null inputs: [values: {id=pokecube:fossil_kabuto} tag: null key: ] shapeless: false map:
-WARNING: Error with a recipe, Error for: output: null inputs: [values: {id=minecraft:redstone_block} tag: null key: , values: {id=minecraft:iron_block} tag: null key: , values: {id=minecraft:diamond_block} tag: null key: , values: {id=pokecube:fossil_kabuto} tag: null key: , values: {id=minecraft:potion, tag={Potion:"minecraft:strong_regeneration"}} tag: {Potion:"minecraft:strong_regeneration"} key: ] shapeless: false map:
```
*[TO-DO] Fix this later with more XML/JSON customizations...


***
***
***
Some Edit Stuff for the wiki

- ![#ff0000](https://placehold.it/15/f03c15/000000?text=+) `Mr. RED`
- ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) `Mr. GREEN`
- ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) `Mr. BLUE`
![#ff0000](https://placehold.it/150x40/ff0000/000000?text=IMPORTANT!!!)

