# Jail API

## Overview
The Jail has reworked a lot of the internal structure and now the external api is the same as the internal api. To get started with the Jail api it is suggested to use the static starting point of [JailsAPI](https://github.com/graywolf336/Jail/blob/master/src/main/java/com/graywolf336/jail/JailsAPI.java) which contains methods for getting the [JailManager](http://ci.graywolf336.com/job/Jail/javadoc/com/graywolf336/jail/JailManager.html), [PrisonerManager](http://ci.graywolf336.com/job/Jail/javadoc/com/graywolf336/jail/PrisonerManager.html), and [HandCuffManager](http://ci.graywolf336.com/job/Jail/javadoc/com/graywolf336/jail/HandCuffManager.html).

## Javadoc
The Javadoc is a great place to view what all is possible, a ton of things is possible. Your mind is the limitation...unless the feature hasn't been implemented. :wink: http://ci.graywolf336.com/job/Jail/javadoc/

## Events
The Jail plugin now fires events when certain things happen, the following are the current list of implemented events:
* [PrePrisonerJailedByJailStickEvent](http://ci.graywolf336.com/job/Jail/javadoc/com/graywolf336/jail/events/PrePrisonerJailedByJailStickEvent.html)
* [PrePrisonerJailedEvent](http://ci.graywolf336.com/job/Jail/javadoc/com/graywolf336/jail/events/PrePrisonerJailedEvent.html)
* [PrePrisonerReleasedEvent](http://ci.graywolf336.com/job/Jail/javadoc/com/graywolf336/jail/events/PrePrisonerReleasedEvent.html)
* [PrePrisonerTransferredEvent](http://ci.graywolf336.com/job/Jail/javadoc/com/graywolf336/jail/events/PrePrisonerTransferredEvent.html)
* [PrisonerDeathEvent](http://ci.graywolf336.com/job/Jail/javadoc/com/graywolf336/jail/events/PrisonerDeathEvent.html)
* [PrisonerJailedEvent](http://ci.graywolf336.com/job/Jail/javadoc/com/graywolf336/jail/events/PrisonerJailedEvent.html)
* [PrisonerReleasedEvent](http://ci.graywolf336.com/job/Jail/javadoc/com/graywolf336/jail/events/PrisonerReleasedEvent.html)
* [PrisonerTimeChangeEvent](http://ci.graywolf336.com/job/Jail/javadoc/com/graywolf336/jail/events/PrisonerTimeChangeEvent.html) - warning: this is async
* [PrisonerTransferredEvent](http://ci.graywolf336.com/job/Jail/javadoc/com/graywolf336/jail/events/PrisonerTransferredEvent.html)

## maven repo
The url to the maven repo which Jail is hosted at is: http://repo.graywolf336.com/