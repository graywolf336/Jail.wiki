# Jail API

## Overview
The Jail has reworked a lot of the internal structure and now the external api is the same as the internal api. To get started with the Jail api it is suggested to use the static starting point of [JailsAPI](https://github.com/graywolf336/Jail/blob/master/src/main/java/com/graywolf336/jail/JailsAPI.java) which contains methods for getting the [JailManager](https://ci.craftyn.com/job/Jail/javadoc/com/graywolf336/jail/JailManager.html), [PrisonerManager](https://ci.craftyn.com/job/Jail/javadoc/com/graywolf336/jail/PrisonerManager.html), and [HandCuffManager](https://ci.craftyn.com/job/Jail/javadoc/com/graywolf336/jail/HandCuffManager.html).

## Javadoc
The Javadoc is a great place to view what all is possible, a ton of things is possible. Your mind is the limitation...unless the feature hasn't been implemented. :wink: https://ci.craftyn.com/job/Jail/javadoc/

## Events
The Jail plugin now fires events when certain things happen, the following are the current list of implemented events:
* [PrePrisonerJailedByJailStickEvent](https://ci.craftyn.com/job/Jail/javadoc/com/graywolf336/jail/events/PrePrisonerJailedByJailStickEvent.html)
* [PrePrisonerJailedEvent](https://ci.craftyn.com/job/Jail/javadoc/com/graywolf336/jail/events/PrePrisonerJailedEvent.html)
* [PrePrisonerReleasedEvent](https://ci.craftyn.com/job/Jail/javadoc/com/graywolf336/jail/events/PrePrisonerReleasedEvent.html)
* [PrePrisonerTransferredEvent](https://ci.craftyn.com/job/Jail/javadoc/com/graywolf336/jail/events/PrePrisonerTransferredEvent.html)
* [PrisonerDeathEvent](https://ci.craftyn.com/job/Jail/javadoc/com/graywolf336/jail/events/PrisonerDeathEvent.html)
* [PrisonerJailedEvent](https://ci.craftyn.com/job/Jail/javadoc/com/graywolf336/jail/events/PrisonerJailedEvent.html)
* [PrisonerReleasedEvent](https://ci.craftyn.com/job/Jail/javadoc/com/graywolf336/jail/events/PrisonerReleasedEvent.html)
* [PrisonerTimeChangeEvent](https://ci.craftyn.com/job/Jail/javadoc/com/graywolf336/jail/events/PrisonerTimeChangeEvent.html) - warning: this is async
* [PrisonerTransferredEvent](https://ci.craftyn.com/job/Jail/javadoc/com/graywolf336/jail/events/PrisonerTransferredEvent.html)

## maven repo
The url to the maven repo which Jail is hosted at is: https://repo.craftyn.com/