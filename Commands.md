## Syntax
When reading the usage of a command, the syntax used is:
* `[]` - indicates it is required
* `()` - indicates it is optional
* `|` - indicates anything before or after it can be used, but not at the same time
* `[-t time]` - indicates that `-t` is required along with a value provided after it where `time` is

## Commands
* [[/jail|Jail-Command]] - The main command, for jailing players
* [[/jail check|jail-check]] - Command for checking if someone is jailed
* [[/jail clear|jail-clear]] - Command for clearing jails
* [[/jail confirm|jail-confirm]] - Command for confirming certain actions, usually like deletions
* [[/jail createcell|jail-createcell]] - Command for creating cells.
* [[/jail create|jail-create]] - Command for creating jails.
* [[/jail deletecell|jail-deletecell]] - Command for deleting one cell in a jail.
* [[/jail deletecells|jail-deletecells]] - Command for deleting all the cells in a jail.
* [[/jail delete|jail-delete]] - Command for deleting a jail.
* [[/jail help|Jail-Help]] - Command for viewing help in game.
* [[/jail listcells|jail-listcells]] - Command for listing all the cells in a jail.
* [[/jail list|jail-list]] - Command for listing all the jails or listing all the prisoners in a jail.
* [[/jail mute|Jail-Mute]] - Command to mute someone who is jailed.
* [[/jail pay|Jail-Pay]] - Command for paying your way out of jail.
* [[/jail record|Jail-Record]] - Command for viewing a player's record in jail, since version 3.
* [[/jail reload|Jail-Reload]] - Command for reloading the plugin's configuration.
* [[/jail signs|Jail-Signs-Command]] - Command for cleaning, refreshing, and verifying signs on cells in a jail.
* [[/jail status|Jail-Status]] - Command to check if you're jailed or not.
* [[/jail stick|Jail-Stick]] - Command for toggling the usage of jail sticks
* [[/jail stop|Jail-Stop]] - Command to stop creating anything.
* [[/jail telein|Jail-Teleport-In]] - Command for teleporting to the teleport in of the jail.
* [[/jail teleout|Jail-Teleport-Out]] - Command for teleporting to the out of the jail.
* [[/jail time|jail-time]] - Command for adjusting a player's time
* [[/jail transferall|Jail-Transfer-All]] - Command for transferring all the prisoners in one jail to another.
* [[/jail transfer|Jail-Transfer]] - Command to transfer a prisoner from one jail to another.
* [[/jail version|jail-version]] - Command for seeing the current version you're on
* [[/jail vote|jail-vote]] - Command for voting to get someone jailed.
* [[/handcuff|Handcuff]] - Command to handcuff someone, basically freeze them in place.
* [[/unhandcuff|Unhandcuff]] - Command to remove someone's handcuffs.
* [[/unjail|Unjail]] - Command to unjail someone.
* [[/unjailforce|Unjail-force]] - Command to unjail someone, aka delete all their jail data.
* [[/togglejaildebug|Toggle-Jail-Debug]] - Command to toggle the debugging state of the plugin.

## Tab Complete
All commands have tab completion enabled on them except a few. The following don't and are in the works:
* [[/jail|Jail-Command]]
* [[/jail transfer|Jail-Transfer]]