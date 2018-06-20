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
