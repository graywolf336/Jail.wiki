## Command Information
* **Max arguments**: `3`
* **Min arguments**: `2`
* **Needs a player**: `false`
* **Command**: `/jail time`, `/jail t`, `/j time`, `/j t`
* **Permission needed**: `jail.command.jailtime`
* **Usage**: `/jail time [add|remove|show] [player] <time>`

## Arguments
* `add`: For adding time to a player
* `remove`: Removing time from a player
* `show`: For showing how much time a player has left
* `player`: The player's last known name we are interacting with
* `time`: Amount of time to be adding or removing, in jail's usage [[time format]]

## Examples
### Showing Time Example
`/jail time show graywolf336`

This command will show the amount of time `graywolf336` has remaining to serve.

### Adding Time Example
`/jail time add graywolf336 1h`

This command will add one hour to `graywolf336`'s sentence.

### Removing Time Example
`/jail time remove graywolf336 30m`

This command will remove thirty minutes from `graywolf336`'s sentence.