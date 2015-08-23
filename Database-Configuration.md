Database configuration may change the semantics of your database in important ways; this page lists options likely to affect Persistent users.

## MySQL

### Strict Mode

By default, MySQL will truncate too-long values, which can corrupt data (by e.g. truncating a binary file) or cause [unexpected behavior](https://github.com/yesodweb/persistent/issues/122). If you'd like to have MySQL raise an error instead, enable [strict mode](http://dev.mysql.com/doc/refman/5.6/en/innodb-parameters.html#sysvar_innodb_strict_mode). You can enable this by editing your `my.cnf` file:

```
sql_mode="STRICT_ALL_TABLES"
```

or by setting the SQL mode from the MySQL console:

```
SET GLOBAL sql_mode = 'STRICT_ALL_TABLES';
```

## SQLite

Foreign key checks are not enabled by default in SQLite. [This wiki page](https://github.com/yesodweb/yesod/wiki/Activate-foreign-key-checking-in-Sqlite) explains how to enable foreign key checks when using Persistent/Yesod.