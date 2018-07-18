# Import Tables to MariaDB

https://superuser.com/questions/675445/mysql-innodb-lost-tables-but-files-exist

# Create new user with admin priviledges

Login to mysql (either `mysql -u root -p` with root password or)

```bash
sudo mysql
```

and create a new user with root abilities:

```sql
CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'some_very_complex_password';
```


I encountered a similar problem in Ubuntu 14.04 using MariaDB. Instead of trying to change everything I just created a new user.

```sql
GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';
FLUSH PRIVILEGES;
```

# Import and Export

## Export a database

Perform

```sql
mysqldump -u username database_name > file.sql
```
to dump the `database_name` to an sql file.

## Import a database

In order to read in a backup from a sql file perform

```sql
mysql -u username –-password=your_password database_name < file.sql 
```

If the database is not present at all in mysql, you need to create it at first:

```sql
CREATE DATABASE database_name;
```

and then grant all the privileges to the user `new_database_user`, who should operate on the database

```sql
CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON database_name.* To 'newuser'@'localhost' IDENTIFIED BY 'password';
FLUSH PRIVILEGES;
```

## Transfer

Transfer the database via 

```bash
scp db_backup.sql username@hostname-target.com:/home/username/
```

