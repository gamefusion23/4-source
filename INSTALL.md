# How to install 4 Source

[English](#english) | [Русский](#русский)

## English

### WHAT YOU NEED
- **GRAND THEFT AUTO IV FOR PC, VERSION 1.2.0.59 (COMPLETE EDITION).** Older versions do not work.
- **COUNTER-STRIKE: SOURCE WITH ITS FILES UNPACKED.** The present Steam version does not work yet: its files are in `.vpk`
  archives. To check yours, look for the file `cstrike\models\weapons\v_rif_ak47.mdl`.
- **WINDOWS 10 OR 11.**

### WHAT HAS BEEN TESTED
Played by the author on Windows 11 with GTA IV 1.2.0.59 and Counter-Strike: Source 1.0.0.34, in versions 0.5.1 to 0.28.3
of the mod:

| Works in the game | |
|---|---|
| Open city of | Grand Theft Auto IV, The Lost and Damned |
| Guns, 20 of 24 | Glock, USP, Desert Eagle, Dual Elites, M3, XM1014, MAC-10, MP5, UMP45, P90, Galil, AK-47, SG552, M4A1, AUG, Scout, AWP, SG550, G3SG1, M249 |
| Other weapons | knife, HE, flash and smoke grenades, C4 planted and blown up |
| The rest | first-person view, movement, choice of a team, buying, money for kills, death and return, pause menu, spraypaint, `]` on and off, loading another save, `K`, the console command `mission`, teleport `U` on foot and in vehicles, enemies losing sight of you in smoke, your Counter-Strike character seen from outside |

**MISSIONS: ONLY 7 OF 84 HAVE BEEN PLAYED TO THEIR END WITH THE MOD:** Bleed Out, Hostile Negotiation, Blow Your Cover,
Babysitting, Waste Not Want Knots, Museum Piece, Late Checkout. They were started with the console command `mission`, not by
playing the story in order, and it is not confirmed that the game counted them as passed. Three Leaf Clover and The Snow Storm
start and can be played, but were not finished. **All other missions have not been tested.** If one behaves oddly, press `]` to go
back to GTA IV, and keep a copy of your saves.

**Not tried in the game yet:** P228, Five-SeveN, TMP and FAMAS in a fight, the keys `[` and `` ` `` for the character, The Ballad of Gay
Tony, GTA IV from Steam or the Rockstar Games Launcher, choosing the spraypaint and most of the new options.

**Known problems, not solved yet:**
- GTA IV crashed three times in the author's tests: once in the open city, once right after a mission's first cutscene, once
  while loading a save after DISCONNECT. It hung once while another window was in front. The causes are not known.
- Now and then the hero stands still for a moment in a fight.

### WHAT IS NEW
- **Your Counter-Strike character instead of Niko** in vehicles, cutscenes and in third person.
- **Start a mission by its name or number:** `~`, then `mission 44`. `mission` alone shows the list of 84. Nothing can be saved
  after that until you load a game.
- **Teleport to the marker** you set on GTA IV's map: `U`, on foot or in a vehicle.
- **Radar and map in the style of Counter-Strike: Source,** with your friends and your enemies. People of the story have their names.
- **Smoke hides you:** GTA IV's people and police do not see through a smoke grenade.
- Mission guards with a gun are called Gunman, not Civilian. Kills count at once.
- The team is asked for only once after loading. `M` changes it.
- Fixed: a mission could not be started again after it failed; the Counter-Strike view dropped out for a moment on the right mouse
  button; a fist blow held the hero; a mission's rocket launcher could not be used.

### DISCLAIMER
4 Source is a non-commercial fan project made for educational, research and experimental purposes: to study how two game
engines work and how the rules of one game behave inside another. It is free, it is not for sale, and it comes as it is,
without any warranty: you use it at your own risk.

It contains no files of Grand Theft Auto IV or Counter-Strike: Source, and you need your own legally obtained copies of both
games. It is not affiliated with, endorsed by, or sponsored by Valve, Rockstar Games or Take-Two Interactive. All trademarks
and copyrights belong to their respective owners. If you are a rights holder and have a question, please open an issue.

### DOWNLOAD
[Open the release page](https://github.com/gamefusion23/4-source/releases/latest) and take `4-Source-0.28.3.zip` under
**Assets** at the bottom. Do not take "Source code": the mod is not in it.

### INSTALL
1. Copy your saves first. They are usually in `Documents\Rockstar Games\GTA IV` or `%LOCALAPPDATA%\Rockstar Games\GTA IV`.
2. Right-click the ZIP, choose **Extract All**, and unpack it into a folder of its own, for example
   `Documents\4 Source`. Do not start the mod from inside the ZIP. You do not need to copy anything into the game
   folders.
3. Start `SourceGTA4.exe`. Always start the game with this file.
4. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**: the file is new and not signed.
5. The mod looks for your games by itself. If it asks for a folder, choose:
   - GTA IV: the folder with `GTAIV.exe`;
   - Counter-Strike: Source: the folder with the `cstrike` folder.
6. Start a new game or load your save. It begins as the usual GTA IV.
7. Press `]` and choose a team. Press it again to go back to GTA IV.

### IF IT DOES NOT WORK
| Problem | What to do |
|---|---|
| "This version of GTA 4 is not supported" | You need 1.2.0.59 (Complete Edition). |
| "This CS: Source keeps its files in .vpk archives" | This is the Steam version. The mod cannot read it yet. |
| The antivirus removed the exe or the dll | The mod loads a DLL into the game, and some antivirus programs warn about that. Compare the ZIP with the SHA-256 sum on the release page, then restore the file. |
| A game was moved to another folder | Delete `%LOCALAPPDATA%\SourceGTA4\launcher.ini` and start the mod again. |
| The key `]` does nothing | Check that you started the game with `SourceGTA4.exe`. |
| No map, no saving | They are GTA IV's own: press `]`, then `Esc`. |
| The game crashes | Try without other mods (ScriptHook, FusionFix, ENB, trainers). |

Still broken? [Report it here](https://github.com/gamefusion23/4-source/issues/new?template=bug_report.yml) and attach
`%LOCALAPPDATA%\SourceGTA4\sourcegta4.log`. The log can show your Windows user name: blank it out first.

### UNINSTALL
Delete the mod's folder and `%LOCALAPPDATA%\SourceGTA4`. The game folders were not changed.

## Русский

### ЧТО НУЖНО
- **GRAND THEFT AUTO IV ДЛЯ ПК, ВЕРСИЯ 1.2.0.59 (COMPLETE EDITION).** Старые версии не подходят.
- **COUNTER-STRIKE: SOURCE С РАСПАКОВАННЫМИ ФАЙЛАМИ.** Нынешняя версия из Steam пока не подходит: её файлы лежат в архивах
  `.vpk`. Проверить свою просто: в ней должен быть файл `cstrike\models\weapons\v_rif_ak47.mdl`.
- **WINDOWS 10 ИЛИ 11.**

### ЧТО ПРОВЕРЕНО
Автор играл на Windows 11 с GTA IV 1.2.0.59 и Counter-Strike: Source 1.0.0.34, версии мода от 0.5.1 до 0.28.3:

| Работает в игре | |
|---|---|
| Открытый город | Grand Theft Auto IV, The Lost and Damned |
| Стволы, 20 из 24 | Glock, USP, Desert Eagle, Dual Elites, M3, XM1014, MAC-10, MP5, UMP45, P90, Galil, AK-47, SG552, M4A1, AUG, Scout, AWP, SG550, G3SG1, M249 |
| Другое оружие | нож, HE, флешка, дым, C4 (заложена и взорвана) |
| Остальное | вид от первого лица, движение, выбор команды, покупка, деньги за убийства, смерть и возвращение, меню паузы, спрей, включение и выключение на `Ъ`, загрузка другого сохранения, `K`, команда консоли `mission`, телепорт на `U` пешком и на транспорте, дым скрывает вас от врагов, боец CS вместо Нико со стороны |

**МИССИИ: ДО КОНЦА С МОДОМ СЫГРАНЫ ТОЛЬКО 7 ИЗ 84:** Bleed Out, Hostile Negotiation, Blow Your Cover, Babysitting,
Waste Not Want Knots, Museum Piece, Late Checkout. Их запускали командой консоли `mission`, а не проходили сюжет по порядку, и
не подтверждено, что игра засчитала их пройденными. Three Leaf Clover и The Snow Storm начинаются и играются, но до конца не
доведены. **Остальные миссии не проверены.** Если миссия ведёт себя странно, нажмите `Ъ`, чтобы вернуться к обычной GTA IV, и
храните копию сохранений.

**В игре ещё не пробовали:** P228, Five-SeveN, TMP и FAMAS в бою, клавиши `Х` (`[`) и `Ё` для выбора бойца, The Ballad of Gay Tony,
GTA IV из Steam и Rockstar Games Launcher, выбор спрея и большую часть новых настроек.

**Известные проблемы, ещё не решены:**
- У автора GTA IV вылетела три раза: в открытом городе, сразу после первой сцены миссии и при загрузке после DISCONNECT. Один
  раз она зависла, когда впереди было другое окно. Причины неизвестны.
- Изредка герой на миг замирает в бою.

### ЧТО НОВОГО ПОСЛЕ 0.18.0
- Боец CS вместо Нико в машине, в роликах и от третьего лица.
- Запуск миссии по имени или номеру: `~`, потом `mission 44`. Просто `mission` покажет список. После этого нельзя сохраняться,
  пока вы не загрузите игру.
- Телепорт к метке на карте GTA IV: `U` (`Г`), пешком или на транспорте.
- Радар и карта в стиле CS: Source, на них видны друзья и враги.
- Люди и полиция GTA IV не видят сквозь дымовую гранату.
- Выбор команды только один раз после загрузки, сменить её можно на `M`.
- Проваленную миссию можно начать снова.

### ДИСКЛЕЙМЕР
4 Source: некоммерческий фанатский проект, сделанный в учебных, исследовательских и экспериментальных целях. Он бесплатный,
предоставляется «как есть», без гарантий, вы используете его на свой риск. Файлов GTA IV и Counter-Strike: Source в нём нет:
нужны ваши собственные законно полученные копии обеих игр. Проект не связан с Valve, Rockstar Games и Take-Two Interactive.
Все права и товарные знаки принадлежат их владельцам.

### СКАЧАТЬ
[Откройте страницу релиза](https://github.com/gamefusion23/4-source/releases/latest) и скачайте `4-Source-0.28.3.zip`
внизу, в разделе **Assets**. «Source code» не скачивайте: мода там нет.

### УСТАНОВКА
1. Сначала скопируйте свои сохранения. Обычно они в `Документы\Rockstar Games\GTA IV` или
   `%LOCALAPPDATA%\Rockstar Games\GTA IV`.
2. Нажмите на ZIP правой кнопкой, выберите **«Извлечь все»** и распакуйте в отдельную папку, например
   `Документы\4 Source`. Не запускайте мод прямо из архива. В папки игр ничего копировать не нужно.
3. Запустите `SourceGTA4.exe`. Всегда запускайте игру этим файлом.
4. Если появилось окно «Система Windows защитила ваш компьютер», нажмите **«Подробнее»**, затем **«Выполнить в любом
   случае»**: файл новый и без цифровой подписи.
5. Мод сам ищет игры. Если он попросит папку, выберите:
   - GTA IV: папку, где лежит `GTAIV.exe`;
   - Counter-Strike: Source: папку, где лежит папка `cstrike`.
6. Начните новую игру или загрузите сохранение. Сначала идёт обычная GTA IV.
7. Нажмите `Ъ` (`]`) и выберите команду. Та же клавиша ещё раз вернёт обычную GTA IV.

### ЕСЛИ НЕ РАБОТАЕТ
| Проблема | Что делать |
|---|---|
| «Эта версия GTA 4 не подходит» | Нужна 1.2.0.59 (Complete Edition). |
| «В этой CS Source файлы лежат в архивах .vpk» | Это версия из Steam. Мод её пока не читает. |
| Антивирус удалил exe или dll | Мод загружает DLL в игру, и некоторые антивирусы на это ругаются. Сверьте ZIP с суммой SHA-256 на странице релиза и восстановите файл. |
| Игра переехала в другую папку | Удалите `%LOCALAPPDATA%\SourceGTA4\launcher.ini` и запустите мод снова. |
| Клавиша `Ъ` не действует | Проверьте, что игра запущена через `SourceGTA4.exe`. |
| Нет карты и сохранения | Они в самой GTA IV: нажмите `Ъ`, потом `Esc`. |
| GTA IV стала английской | В `%LOCALAPPDATA%\SourceGTA4\launcher.ini`, в разделе `[game]`, напишите `language=ru-RU`. |
| Игра вылетает | Попробуйте без других модов (ScriptHook, FusionFix, ENB, трейнеры). |

Не помогло? [Напишите сюда](https://github.com/gamefusion23/4-source/issues/new?template=bug_report.yml) и приложите
`%LOCALAPPDATA%\SourceGTA4\sourcegta4.log`. В логе может быть имя вашего пользователя Windows: сотрите его перед отправкой.

### УДАЛЕНИЕ
Удалите папку мода и `%LOCALAPPDATA%\SourceGTA4`. Папки игр мод не менял.
