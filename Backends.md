# SQLite
* ✔️ Lightweight
* ✔️ Portable (single file)
* ✔️ Easy setup
* ⚠️ Knowledge of the SQL syntax is **highly** recommended
* ⚠️ Doesn't have a web interface(1) for managing your `domains`, `mailboxes` and `aliases`
* ⚠️ Can't handle multiple requests at the same and is therefor only recommended if you've a small (<10) userbase
* ⚠️ Localhost only; can't be used by external services/containers
* ❌ Changing passwords via e.g. webmail client won't be possible
* ❌ No user-management/security. Database is only protected by file permissions

> 1) There's [phpliteadmin][1]. However this lives in the _WEB_ userspace and the database will be within the _MAIL_ userspace, meaning that the file won't be read- or writable by the webserver.

# MySQL
* ✔️ Commonly used
* ✔️ Can be accessed via `TCP/IP` by external services/containers
* ✔️ Can be managed by web interfaces, like [phpMyAdmin][2]
* ✔️ Changing passwords via e.g. webmail client will possible
* ⚠️ Requires additional configuration to setup databases and users
* ❌ Not as easy to backup/restore; a periodic execution of `mysqldump` is highly recommended
* ❌ Requires additional system service provided by `mariadb-server` (recommended), `mysql-server`, or `percona-server`

<!-- REFERENCES -->
[1]:https://www.phpliteadmin.org/
[2]:https://www.phpmyadmin.net/