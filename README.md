# IFProject Translation Repo

This repo is used for storing and letting download the translation data for IFProject.

This repo will include:
- Translated assets
- Translated strings 
- Translated story lines

all made by community.

## Guidelines

Files must follow the following file structure:

```
-- <root>
  -- en/              Language Code
    -- story_text/    This is meant for story texts
    -- strings/       This is meant for various elements such as card names, ui strings, enemies etc
        -- container/ This is for characters name, description, card name etc. 
        -- ui_prefab/ This is for UI elements
    -- <other path>/  This is for whatever reason you find more assets to translate you are more than welcome to provide it. (It will follow the mods folder structure of IFProject)
  -- zh-CN/           Example of other language
    -- story_text/
    -- strings/       
        -- container/ 
        -- ui_prefab/ 
    -- <other path>/
```

You can take as example the `en` language which will be provided as main development language.

## How to contribute?

Simply make a Pull Request on this repository with your work. I will test it and then if it's ok I will merge it into main and make it accessible to the users.

## Credits

WIP