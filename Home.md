                                                      **Some of The Most Important SQL Commands**
SELECT - extracts data from a database
UPDATE - updates data in a database
DELETE - deletes data from a database
INSERT INTO - inserts new data into a database
CREATE DATABASE - creates a new database
ALTER DATABASE - modifies a database
CREATE TABLE - creates a new table
ALTER TABLE - modifies a table
DROP TABLE - deletes a table
CREATE INDEX - creates an index (search key)
DROP INDEX - deletes an index


1.** The SQL CREATE DATABASE Statement**
The CREATE DATABASE statement is used to create a new SQL database.

Syntax
CREATE DATABASE databasename;

Example
The following SQL statement creates a database called "testDB":
CREATE DATABASE testDB;

2. **The SQL DROP DATABASE Statement**
The DROP DATABASE statement is used to drop an existing SQL database.

Syntax
DROP DATABASE databasename;

Example
DROP DATABASE testDB;

3. SQL BACKUP DATABASE for SQL Server
The BACKUP DATABASE statement is used in SQL Server to create a full back up of an existing SQL database.

Syntax
BACKUP DATABASE databasename
TO DISK = 'filepath';

The SQL BACKUP WITH DIFFERENTIAL Statement
A differential back up only backs up the parts of the database that have changed since the last full database backup.

Syntax
BACKUP DATABASE databasename
TO DISK = 'filepath'
WITH DIFFERENTIAL;

BACKUP DATABASE Example
The following SQL statement creates a full back up of the existing database "testDB" to the D disk:

Example
BACKUP DATABASE testDB
TO DISK = 'D:\backups\testDB.bak';

4. 