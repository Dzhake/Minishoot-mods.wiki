Welcome to the Minishoot-mods wiki!

# Dzhakes mod
## Latest Release
https://cdn.discordapp.com/attachments/772136673759985667/1226901668952670298/Assembly-CSharp.dll?ex=66267438&is=6613ff38&hm=bdd854810cef097c3552c43379a3a8b149ac4e9a43da86d68bfdfa4512391d0f&

## How to use
Go to `Steam/steamapps/common/Minishoot' Adventure/Windows/` (or maybe not windows, should work on any platform) `Minishoot_Data/Managed/`,  copy Assembly-CSharp.dll from there somewhere, to have backup (that's VERY important part). Then, put file from latest release there. Then, go a few folders back, to `Minishoot' Adventure/`, and create there folder called `Dzhakes mod` (next to Windows or something). Inside `Dzhakes mod` create file `config.txt`.

## Config.txt
Config.txt is config for my mod. Syntax is `key:value1:value2:valueX..`, etc., but in most cases it's just `key:value`.
## Keys and values

### EnemyBulletSpeed, EnemyPatternSpeed, EnemyMovingSpeed, EnemyHp, GameSpeed
Those multiply values, you just write `X:multiplier`. Example: if you write `EnemyHp:2` enemies will have x2 hp.

### PlayerHasOneHp
If `True`, then player dies after getting hit, no matter how many hp player has (dodge is really cool now :D)
(ex. `PlayerHasOneHp:True`)

### IronMode
If `True`, then save file is erased if you die. Really funny with PlayerHasOneHp. Please, keep in mind that i'm not responsible if you will accidetally lose save file which you don't want to lose.

### SkipIntro
If `True`, then you will skip intro cutscene+text when creating new savefile.

### PracticeMode
If `True`, then after you kill the boss, you and boss will respawn.

### DisableHUD
Self-explanatory

### StartingItems
A list of item names, separated by commas. Names are Case Insensitive. Avaible values: `SuperShot,Boost,Dash,Hover,Primodial Crystal,Idol Of Protection,Idol Of Time,Idol Of Spirits,Overcharge,Compass,Village Star,Ancient Astrolabe,Crystal Bullet,Lucky Heart,Enchanted Heart,Enchanted Powers,Advanced Energy,Vengeful Talisman,Wounded Heart,Resotoration Enchancer,Spirit Dash`. For items to the right ("Modules") you can also use position, by putting `x;y`. Examples: `4;5` - spirit dash, `1;1` - Primodial Crystal. Please, keep in mind that spaces matter, don't place spaces without need or you may not get your item.
### PlayerStat
`PlayerStat:StatName:Value`. Multiplies specified stat. Stat names are Case Insensitive. Avaible stat names: `FireRange,Damage,FireRate,BoostSpeed,MoveSpeed,BulletSpeed,CriticChance`.