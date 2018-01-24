# SQLite
* ✔️ Lightweight
* ✔️ Portable (single file)
* ✔️ Easy setup
* ⚠️ Knowledge of the SQL syntax is **highly** recommended
* ⚠️ Doesn't have a web interface[1] for managing your `domains`, `mailboxes` and `aliases`
* ⚠️ Can't handle multiple requests at the same and is therefor only recommended if you've a small (<10) userbase
* ❌ Changing passwords via e.g. webmail client won't be possible
* ❌ No user-management/security. Database is only protected by file permissions

> [1] There's [phpliteadmin][1]. However this lives in the `www` userspace and the database we'll be using will be owned by `postfix` and `dovecot`, meaning that the file won't be read- or writable by the webserver.

# MySQL
* ✔️ Commonly used
* ⚠️ 
* ❌ 

<!-- REFERENCES -->
[1]:https://www.phpliteadmin.org/