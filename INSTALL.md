# How to install 4 Source

[English](#english) | [Русский](#русский)

## English

### WHAT YOU NEED
- **GRAND THEFT AUTO IV FOR PC, VERSION 1.2.0.59 (COMPLETE EDITION).** Older versions do not work.
- **COUNTER-STRIKE: SOURCE WITH ITS FILES UNPACKED.** The present Steam version does not work yet: its files are in `.vpk`
  archives. To check yours, look for the file `cstrike\models\weapons\v_rif_ak47.mdl`.
- **WINDOWS 10 OR 11.**

### WHAT HAS BEEN TESTED
Played by the author on Windows 11 with GTA IV 1.2.0.59 and Counter-Strike: Source 1.0.0.34, in versions 0.5.1 to 0.16.9
of the mod:

| Works in the game | |
|---|---|
| Open city of | Grand Theft Auto IV, The Lost and Damned |
| Guns, 16 of 24 | Glock, USP, Desert Eagle, Dual Elites, M3, XM1014, MAC-10, MP5, UMP45, Galil, AK-47, M4A1, AUG, Scout, SG550, M249 |
| Other weapons | knife, HE, flash and smoke grenades, C4 planted and blown up |
| The rest | first-person view, movement, choice of a team, buying, money for kills, death and return, pause menu, spraypaint, `]` on and off, loading another save, `K` |

**THE MISSIONS HAVE NOT BEEN TESTED YET.** The mod was played in the open city. A mission may behave oddly or not be possible to
finish: press `]` to go back to GTA IV for it, and keep a copy of your saves.

**Not tried in the game yet either:** P228, Five-SeveN, TMP, P90, FAMAS, SG552, AWP and G3SG1 in a fight, the console, The Ballad of
Gay Tony, GTA IV from Steam or the Rockstar Games Launcher, and what is new in 0.17.0 and 0.18.0: choosing the spraypaint and
the new options (keys, name, brightness). These were checked only by the mod's own automatic tests, except for the Steam and
Rockstar versions, which were not checked at all.

**Known problem:** in one session GTA IV crashed after seven and a half minutes. The cause is not known; it has not come back.

### DISCLAIMER
4 Source is a non-commercial fan project made for educational, research and experimental purposes: to study how two game
engines work and how the rules of one game behave inside another. It is free, it is not for sale, and it comes as it is,
without any warranty: you use it at your own risk.

It contains no files of Grand Theft Auto IV or Counter-Strike: Source, and you need your own legally obtained copies of both
games. It is not affiliated with, endorsed by, or sponsored by Valve, Rockstar Games or Take-Two Interactive. All trademarks
and copyrights belong to their respective owners. If you are a rights holder and have a question, please open an issue.

### DOWNLOAD
[Open the release page](https://github.com/gamefusion23/4-source/releases/latest) and take `4-Source-0.18.0.zip` under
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
Автор играл на Windows 11 с GTA IV 1.2.0.59 и Counter-Strike: Source 1.0.0.34, версии мода от 0.5.1 до 0.16.9:

| Работает в игре | |
|---|---|
| Открытый город | Grand Theft Auto IV, The Lost and Damned |
| Стволы, 16 из 24 | Glock, USP, Desert Eagle, Dual Elites, M3, XM1014, MAC-10, MP5, UMP45, Galil, AK-47, M4A1, AUG, Scout, SG550, M249 |
| Другое оружие | нож, HE, флешка, дым, C4 (заложена и взорвана) |
| Остальное | вид от первого лица, движение, выбор команды, покупка, деньги за убийства, смерть и возвращение, меню паузы, спрей, включение и выключение на `Ъ`, загрузка другого сохранения, `K` |

**МИССИИ ЕЩЁ НЕ ПРОВЕРЕНЫ.** С модом играли только в открытом городе. Миссия может вести себя странно или не пройтись: тогда
нажмите `Ъ`, чтобы вернуться к обычной GTA IV, и храните копию сохранений.

**Также в игре ещё не пробовали:** P228, Five-SeveN, TMP, P90, FAMAS, SG552, AWP и G3SG1 в бою, консоль, The Ballad of Gay Tony,
GTA IV из Steam и Rockstar Games Launcher, а также новое в 0.17.0 и 0.18.0: выбор спрея и новые настройки (клавиши, имя,
яркость). Это проверено только автоматическими проверками мода, а версии из Steam и Rockstar не проверены совсем.

**Известная проблема:** один раз GTA IV вылетела через семь с половиной минут. Причина неизвестна, больше это не повторялось.

### ДИСКЛЕЙМЕР
4 Source: некоммерческий фанатский проект, сделанный в учебных, исследовательских и экспериментальных целях. Он бесплатный,
предоставляется «как есть», без гарантий, вы используете его на свой риск. Файлов GTA IV и Counter-Strike: Source в нём нет:
нужны ваши собственные законно полученные копии обеих игр. Проект не связан с Valve, Rockstar Games и Take-Two Interactive.
Все права и товарные знаки принадлежат их владельцам.

### СКАЧАТЬ
[Откройте страницу релиза](https://github.com/gamefusion23/4-source/releases/latest) и скачайте `4-Source-0.18.0.zip`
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
