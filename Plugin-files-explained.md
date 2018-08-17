# Plugin files - explained (a.k.a Plugin configuration section)

## Table of contents
**Basic files**
* [arenas.yml](https://github.com/Plajer-Lair/BuildBattle/wiki/Plugin-files-explained#arenasyml)
* [bungee.yml](https://github.com/Plajer-Lair/BuildBattle/wiki/Plugin-files-explained#bungeeyml)
* [config.yml](https://github.com/Plajer-Lair/BuildBattle/wiki/Plugin-files-explained#configyml)
* [mysql.yml](https://github.com/Plajer-Lair/BuildBattle/wiki/Plugin-files-explained#mysqlyml)

**Additional content**
* [Language and l10n (locale)](https://github.com/Plajer-Lair/BuildBattle/wiki/Plugin-files-explained#language-and-locales)
* [Stats storage types](https://github.com/Plajer-Lair/BuildBattle/wiki/Plugin-files-explained#stats-storage-types)

***

## Basic files

### arenas.yml
This file is only for in-game usage. It's not recommended to edit it while the server is on!
The file contains all information about created arenas.

***

### bungee.yml
BungeeCord configuration is there. You must enable bungee support first in **config.yml**. Set **BungeeActivated** to **true** to enable it.

### 💡 What is MOTD Manager?
MOTD Manager modifies server's MOTD to make it readable by Server Bungeecord systems like [Timo Cloud](https://www.spigotmc.org/resources/timocloud-the-most-efficient-cloud-system.53757/) and [Bungee Signs](https://www.spigotmc.org/resources/bungeesigns.6563/). MOTD is based on game state if that option is enabled.

***

### config.yml
config.yml is very well commented. No need to explain more any part of it.

**Part of config.yml**

![](https://i.imgur.com/EqhcIrk.png)

***

### mysql.yml
Here you can set up MySQL plugin configuration.
You need to enable MySQL first in **config.yml**. Set **DatabaseActivated** option to **true**.

**This is mysql.yml file with explanations of individual options.**
![](https://i.imgur.com/m31nvuz.png)

## Additional content

### Language and locales
Plugin is 95% translatable via **language.yml** file.

![](https://i.imgur.com/svoppHN.png)

However, you can use localization support which was implemented in BB 3.

To change locale of plugin go to **config.yml** and modify **locale** value.

![](https://i.imgur.com/avlfYLU.png)

**Valid localizations:**
* ![](https://www.icon2s.com/wp-content/uploads/2013/08/00_cctld-gb.png) default (English)
* ![](https://www.icon2s.com/wp-content/uploads/2013/08/00_cctld-pl.png) pl (Polish/Polski)
* ![](https://www.icon2s.com/wp-content/uploads/2013/08/00_cctld-de.png) de (German/Deutsch) (by Tigerkatze)
* ![](https://www.icon2s.com/wp-content/uploads/2013/08/00_cctld-es.png) es (Spanish/Español) (by POEditor contributors)
* ![](https://www.icon2s.com/wp-content/uploads/2013/08/00_cctld-hu.png) hu (Hungarian/Magyar) (by POEditor contributors)
* ![](https://www.icon2s.com/wp-content/uploads/2013/08/00_cctld-vn.png) vn (Vietnamese/Việt) (by POEditor contributors)
* ![](https://www.icon2s.com/wp-content/uploads/2013/08/00_cctld-cn.png) zh (Chinese (Simplified)/简体中文) (by POEditor contributors)
* ![](https://www.icon2s.com/wp-content/uploads/2013/08/00_cctld-kr.png) kr (Korean/한국의) (by POEditor contributors)
* ![](https://www.icon2s.com/wp-content/uploads/2013/08/00_cctld-tr.png) tr (Turkish/Türk) (by POEditor contributors)
* ![](https://www.icon2s.com/wp-content/uploads/2013/08/00_cctld-id.png) id (Indonesian/Indonesia) (by POEditor contributors)

***

### Stats storage types
**Current stats storage types for player statistics:**
* Flat file (.yml) - enabled by default
* MySQL (database) - can be enabled in config.yml (see [mysql.yml](https://github.com/Plajer-Lair/BuildBattle/wiki/Plugin-files-explained#mysqlyml))