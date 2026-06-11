### How to reset superuser postgres password on Mac
(https://sysadminsage.com/how-to-change-postgres-password/)
1. find where the location of pg_hba.conf 

   ps aux | grep postgres

   which shows all the postgres processes running on your machine. From the list you should see one with the format ... -D ...., e.g 

   root            4155   0.0  0.0  2432908     68   ??  S     6May13   0:00.01 sudo su postgres -c /opt/local/lib/postgresql84/bin/postgres -D /opt/local/var/db/postgresql84/defaultdb -p 5432

   the -D means directory

2. execute sudo su and then change to the directory where the pg_hba.conf file is located, e.g. /opt/local/var/db/postgresql84/defaultdb.

3. back up the pg_hba.conf file

4. modify the pg_hba.conf file to change the method to trust

5. run the reload program under the folder where the database is installed

6. run the sql shell program under the folder where the database is installed

7. input Server, Database, Port & Username

8. execute psql -U postgres (it may not be needed)

9. execute ALTER USER postgres WITH PASSWORD ‘your_new_secure_password’

10. type \q and hit enter to exit psql

11. revert the pg_hba.conf file to the original setting.

