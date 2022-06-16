### Commands to create a DB user
```sql
CREATE USER 'githubcontrib'@'10.%' IDENTIFIED BY 'password';
GRANT ALL ON `githubcontrib`.* to 'githubcontrib'@'10.%';
FLUSH PRIVILEGES;
```