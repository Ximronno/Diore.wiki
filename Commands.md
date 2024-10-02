# Commands and Permissions
#### List of plugin commands
Syntax: `<this>` indicates a required argument, `[this]` is an optional argument. See permissions for more details about permissions.
> Any command below that start with /balance also works with the alias /bal.

## Player commands
#### The following commands are accessible to all players by default.

| Syntax | Description | Permission |
|----------|----------|----------|
| `/balance` or `/balance info`|Shows balance information, and opens main menu|diore.balance|
| `/balance help`| Shows all subcommands of /balance|diore.balance.help|
| `/balance leaderboard [sortType]`|Shows top 5 richest accounts|diore.balance.leaderboard|
| `/balance locale <language>`|Changes your personal language used for messages and menus. Must be a valid language code (see tab completion).|diore.balance.locale|
| `/balance private <bool>`|Sets the privacy of your account, if `true`, than nobody can see your balance amount, if `false`, everybody can see your balance|diore.balance.privacy|
| `/balance deposit <amount>`|Deposits your currency to your account|diore.balance.deposit|
| `/balance withdraw <amount>`|Withdraws your currency from your account|diore.balance.withdraw|
| `/balance transfer <player> <amount>`|Transfers currency from your account to targeted account|diore.balance.transfer|
| `/balance admin help`|Shows all useful information for /balance admin|diore.balance.admin.help|
| `/balance admin add <player> <amount>`|Adds selected amount to selected player. Amount can be negative|diore.balance.admin.add|
| `/balance admin set <player> <amount>`|Sets target balance to selected amount. Amount can be negative|diore.balance.admin.set|

