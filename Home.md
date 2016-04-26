## Welcome to the wiki of Paintball

### About

Paintball is a lobby-structured paintball minigame for minecraft with fun weapons.

### Directory structure

Paintball will create its base directory inside the server's plugins folder at: `<serverRoot>/plugins/Paintball/`

The whole directory structure looks like this:

```ruby
../plugins/ # The server's plugins folder
    +--Paintball/ # Base directory for Paintball
        |-- addons/ # Addons can create sub-folders for their data inside here
        |-- arenas/ # Contains the arenas
        |-- gamemodes/ # Contains sub-folders for the different gamemodes and their settings
        |-- languages/ # Contains language files
             |-- addons/ # Addons can place their language files here
             |-- core/ # Contains the language files for Paintball itself
                 |-- default_enUS.txt
                 +-- ..
        |-- lobbies/ # Contains the lobbies
        |
        |-- config.yml # Contains core Paintball settings
        |-- data.db # SQLite database file which stores player info and statistics
        |-- levels.yml # Contains the levels
        |-- loadouts.yml # Contains the loadouts, ready to be included in shop items
        |-- shop-items.yml # Contains the shop items, ready to be included in the shops
        |-- shops.yml # Contains the shops
        |-- version.dat # Contains versioning information (don't modify this!)
```
