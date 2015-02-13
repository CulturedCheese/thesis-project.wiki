1. `which mysql` or `brew install mysql`
2. `mysql.server stop`
3. `mysql.server start`
4. `mysql -u root` logs in as the root user. adding in the `-p` flag will prompt for a password.
7. `create database dbname`
5. In Bash (not the mysql terminal), load your schema using `mysql -u root dbname < server/schema.sql` on the command line. again, the -u root part sets your username to root
6. log into command line with mysql -u root
7a. `show databases`
8. `use dbname`
9. `create table` statement with the full table description
10. `describe table`