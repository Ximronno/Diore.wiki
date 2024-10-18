# Main Config
#### Guide to the config.yml file

The `config.yml` is the main plugin configuration file found in the `plugins/Diore` folder. It is used for general or miscellaneous config options related to storage/database, external plugin hooks and more.

If an option you see in the config is missing, this page may not have been updated yet or the option may have been removed.

## Options

### SQL
`sql:`
* `enabled` - Whether SQL should be used for data storage (requires a restart to enable).
* `host` - SQL hostname
* `port` - Port (must be number)
* `database` - Database name (must be created already)
* `username` - SQL username
* `password` - SQL password
* `load_delay` - Number of ticks to delay loading data after a player joins, useful for syncing multiple servers to a single database.
* `always_load_on_join` - If true, player data will always be loaded from the database when a player joins, regardless if it is already in memory.

### Saving
`save:`
* `enabled`  -  Whether data for online players should save periodically instead of just when they log out. This is useful if you experience account data losses due to server crashes.
* `cooldown_minutes`  - How often (in minutes) to auto-save.
* `load_saved_accounts` - Preloads all saved accounts, for offline transactions and etc.
* `max_saved_transactions` - Max saved transactions when using YML storage
* `save_missing_paths` - Saves missing paths, should not save anything with default messages configs, helps with new languages creation

### Language
`lang:`
* `default` - The default language for players; must have a file that matches (ex: en_us.yml for en_us)
* `try_detect_client` - if set to `true`, the plugin will try to use the client's language, if available and valid. This is only for players who have not set a language using commands, or if their language was reset after a server restart. If the client language is not a valid plugin language, it will use the `default` language. If set to `false`, all unset players will use the `default` language.

### Hooks
`hooks:`
* `enabled` - Whether the hook to the given plugin should be registered. Hooks will only attempt to be loaded if the given plugin is detected and enabled, so hooks can be set to `true` without having the plugin on the server.

### Console
`console:`
* `use_logger` - Whether to log almost every important action, like when saving account, load account, errors and more.

### On death
`on_death:`
* `killer_steal` - If set to `true`, killer steals from killed balance
* `steal_perc` - Percentage that killer steals from killed balance 
* `min_amount_to_steal` - Minimum amount to steal from another player

### General
`general:`
* `max_withdraw` - Limits the amount that you can withdraw
* `default_balance` - Default balance for new accounts 
* `enable_gui` - If set to `false`, in-game GUI's will not open

### Without category
* `diamond_nugget_name` - Diamond nugget item name, one diamond nugget is 1/10 of diamond ore
* `use_diamonds` - If set to `true`, diamond ores get replaced with regular diamonds
* `use_diamond_nuggets` - If set to `false`, diamond nuggets get replaced with regular diamonds, can not be used with `use_diamonds` set to `true`
