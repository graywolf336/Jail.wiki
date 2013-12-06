## Overview
The configuration has changed drastically in Jail 3.0, if it doesn't automatically convert your config from 2.x please report that. But if you want to start a fresh and configure it yourself here is the information, the default config is located [here](https://gist.github.com/graywolf336/7829032).

## system *section*
* `system.configVersion: 3` don't change this, bad things will happen
* `system.debug: false` true/false if you want to enable debugging, outputs lots of console messages
* `system.language: en` the language code to use, please see [[languages]] for more information
* `system.updateNotifications: true` true/false if you want to be notified when an update is released

## storage *section*
* `storage.type: flatfile` the type of storage to use, can be one of the following: flatfile, sqlite, mysql
* `storage.mysql.host: localhost` the host for the mysql server, if you're using mysql
* `storage.mysql.port: 3306` the port for the mysql server, if you're using mysql
* `storage.mysql.username: root` the username for the mysql server, if you're using mysql
* `storage.mysql.password: password` the password for the user for the mysql server, if you're using mysql