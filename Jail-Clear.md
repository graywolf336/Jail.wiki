## Command Description
This command clears all the jails of prisoners, releasing them the clean way or if provided forcefully. When releasing them the clean way, their inventory will be restored (if enabled) and they will be teleported when they log back in. When forcefully releasing them, they will not get any of their inventory restored and won't be teleported out when they login. Once you type the command, it will prompt you to type `/jail confirm`, [[Jail Confirm]], as this will clear some of your jailed players.

## Command Information
* Max arguments: `2`
* Min arguments: `0`
* Needs a player: `false`
* Command: `/jail clear`, `/jail clearforce`
* Permission needed: `jail.command.jailclear`
* Usage: `/jail clear (-f) (jail)`

## Arguments
* `-f` - Whether the jail(s) should forcefully be cleared, requires the permission `jail.command.jailclearforce`
* `jail` - The name of the jail to clear

## Examples
### Example of Cleanly Clearing all Jails
`/jail clear` - will ask you to confirm that you are _cleanly_ clearing all the prisoners from _all_ the jails.

### Example of _Forcefully_ Clearing all Jails
`/jail clear -f` - will ask you to confirm that you are _forcefully_ clearing all the prisoners from _all_ the jails, meaning all data will just be deleted and no one will be restored anything. **Be careful!**

### Example of Cleanly Clearing a Jail Named `cloud`
`/jail clear cloud` - will ask you to confirm that you are _cleanly_ clearing all the prisoners from the jail named `cloud`.

### Example of _Forcefully_ Clearing a Jail Named `cloud`
`/jail clear -f cloud` - will ask you to confirm that you are _forcefully_ clearing all the prisoners from the jail named `cloud`, meaning all data will just be deleted and no one will be restored anything. **Be careful!**