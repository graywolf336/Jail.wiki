## Command Information
* **Max arguments**: ``n/a``
* **Min arguments**: ``1``
* **Needs a player**: ``false``
* **Command**: ``/jail``, ``/j``
* **Permission needed**: ``jail.command.jail``
* **Usage**: ``/jail [-p name] (-t time) (-j JailName) (-c CellName) (-m Muted) (-r A reason for jailing)``

## Arguments
* **-p**: The player's name being jailing.
* **-t**: The time in minutes for how long the player will be jailed.
* **-j**: The name of the jail.
* **-c**: The name of the cell to send them to.
* **-m**: true/false if the player is to be muted or not.
* **-r**: The reason for jailing a player. This no longer needs quotes for a longer reason.

Any of the arguments/parameters can be mixed and the order doesn't matter, including the reason since the plugin takes what goes after the -r until it finds another argument.

## Example
``/jail -p graywolf336 -t 30 -j cloud -c cell_01 -m true -r For griefing the owner and being a bad guy``

This command will jail the player graywolf336 for 30 minutes in the jail named cloud and put him in the cell named cell_01 for the reason "For griefing the owner and being a bad guy" and will be muted while doing his time.