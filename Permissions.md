# Permissions
#### List of plugin permissions
Permissions are used to grant or restrict access to commands.

## List
 Default column key:

* `true` - All players have the permission by default

* `op` - Only operators have the permission by default

* `false` - No players have the permission by default

| Permission Node | Description/Commands | Default |
|----------|----------|----------|
|diore.balance|`/balance`|true|
|diore.balance.help|`/balance help`|true|
|diore.balance.leaderboard|`/balance leaderboard`|true|
|diore.balance.locale|`/balance locale`|true|
|diore.balance.privacy|`/balance private`|true|
|diore.balance.deposit|`/balance deposit`|true|
|diore.balance.withdraw|`/balance withdraw`|true|
|diore.balance.transfer|`/balance transfer`|true|
|diore.balance.admin|`/balance admin`|op|
|diore.balance.admin.add|`/balance admin add`|op|
|diore.balance.admin.set|`/balance admin set`|op|
|diore.balance.*|Gives all subcommands and command permissions for `/balance`|op|
