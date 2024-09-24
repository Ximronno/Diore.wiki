# Messages
#### Guide to the messages files
The `messages/` folder contains messages and translation files for languages. All content is translatable, including commands, menus, and chat. 

The default language of the server can be set using the `lang.default` option in `config.yml`. If this does not set everyone to your preferred server language, players can run `/balance lang [language]` to set their own language, where `[language]` is a valid four-letter code that is in file name before `.yml`.

## Editing messages
### When editing messages, keep the following in mind:
* Color and formatting is done using the Bukkit color codes, using `&`.
* Do not change any message placeholders that use `{this}` format. These are replaced by the plugin with contextual data or other messages when shown.

## Adding your own language
To add your own language, you need to create messages file, language code before `.yml` doesn't have any limitations, but i prefer using 4 letter code, for example: `en_us`. After you completed your messages file, just add it to `messages/` folder, and after reloading server it should register language.