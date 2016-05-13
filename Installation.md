![Header-Image](http://dev.bukkit.org/thumbman/images/89/435/600x216/pb_header.png.-m1.png)

## Prerequisites

#### Spigot

You must have Spigot (https://www.spigotmc.org/) installed on your server.  
Usually every Paintball release will state which versions of Spigot/Bukkit it is compatible with.

#### Required Dependencies

Paintball releases have all their required dependencies bundled within one '**Paintball-\<version\>.zip**' file:
* **Armory**: This plugins provides the Weapons and other related gadgets. You can find more information about it in the separate [Armory-Wiki](https://github.com/PaintballWarEdition/Armory-Wiki/wiki).
* **BlaCommon**: This plugins provides common utilities and code shared between Armory and Paintball (and potentially other projects).

#### Optional Dependencies

A few additionally features require the following plugins to be running on your server:  
* [Vault](http://dev.bukkit.org/bukkit-plugins/vault/) for [[Vault Rewards]]
* [Votifier](http://dev.bukkit.org/bukkit-plugins/votifier/) or [NuVotifier](https://www.spigotmc.org/resources/nuvotifier.13449/) for [[Votifier Rewards]]
* [Individual Signs](http://dev.bukkit.org/bukkit-plugins/individual-signs/) for individual [[Statistic Signs]]

## Installation

1. Stop your server.
2. Download the latest version of Paintball from [here](http://dev.bukkit.org/bukkit-plugins/paintball_pure_war/files/).
3. Always read the changelogs: These can contain important notices about known issues, or special updating instructions.
4. Extract the **Paintball-\<version\>.zip** file and move all contained files into your servers plugins folder: **Paintball-\<version\>.jar**, **Armory-\<version\>.jar** and **BlaCommon-\<version\>.jar**
5. Start your server.
6. Check the complete console output / server log: If all went well there should be no errors, stack traces, or warnings.

## Directory structure

Paintball will create its base directory inside the server's plugins folder at:  
`<serverRoot>/plugins/Paintball/`

The whole directory structure looks like this:

```ruby
../plugins/ # The server's plugins folder
    +--Paintball/ # Base directory for Paintball
        |-- addons/ # Addons can create sub-folders for their data inside here
        |-- arenas/ # Contains the arenas
        |-- gamemodes/ # Contains sub-folders for the different gamemodes
        |-- languages/ # Contains language files
             |-- addons/ # Addons can place their language files here
             |-- core/ # Contains the language files for Paintball itself
                 |-- default_enUS.txt
                 +-- ..
        |-- lobbies/ # Contains the lobbies
        |
        |-- config.yml # Stores the core Paintball settings
        |-- data.db # SQLite database file which stores player info and statistics
        |-- levels.yml # Stores the levels
        |-- loadouts.yml # Stores the loadouts
        |-- playlists.yml # Stores the playlists
        |-- shop-items.yml # Stores the shop items (for use in shops)
        |-- shops.yml # Stores the shops
        |-- version.dat # Contains versioning information (don't modify this!)
```