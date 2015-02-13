## Command Information
* Max arguments: ``n/a``
* Min arguments: ``1``
* Needs a player: ``false``
* Command: ``/jail``, ``/j``
* Permission needed: ``jail.command.jail``
* Usage: ``/jail [name] (-t time) (-j JailName) (-c CellName) (-a Any cell) (-m Muted) (-r A reason for jailing)``

## Arguments
* ``name``: The player's name being jailing.
* ``-t``: The time in minutes for how long the player will be jailed.
* ``-j``: The name of the jail.
* ``-c``: The name of the cell to send them to.
* ``-i``: If included, makes the player jailed forever (infinite time) no matter what was provided to the time.
* ``-a``: The player should be jailed in the first available cell found.
* ``-m``: If included, makes the player muted.
* ``-r``: The reason for jailing a player. This no longer needs quotes for a longer reason.

Any of the arguments/parameters can be mixed and the order doesn't matter, including the reason since the plugin takes what goes after the -r until it finds another argument.

## Examples
### First Example
``/jail graywolf336 -t 30 -j cloud -c cell_01 -m -r For griefing the owner and being a bad guy``

This command will jail the player graywolf336 for 30 minutes in the jail named cloud and put him in the cell named cell_01 for the reason "For griefing the owner and being a bad guy" and will be muted while doing his time.

### Second Example
``/jail kazeen -t 30d -j leavenworth -m -r Griefing other people's property``

This command will jail the player kazeen for 30 days in the jail named leavenworth with the reason of "Griefing other people's property" and will be muted while doing their time.

### Third Example
``/jail Notch -t 12h -j cloud -amr For being a 1x1 towers guy``

This command will jail the player Notch for 30 minutes in the jail named cloud and put him in the first empty cell found with a reason of "For being a 1x1 towers guy" and will be muted while he serves his time.

### Fourth Example
``/jail _jeb -j cloud -iamr For always changing the color of my sheep!``

This command will jail the player _jeb forever in the jail named cloud and put him in the first empty cell found with a reason of "For always changing the color of my sheep!" and will be muted while he serves his time.