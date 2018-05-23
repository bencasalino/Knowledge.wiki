
Databases(Relational)

https://github.com/gSchool/sql-curriculum 


Relational Database: Other tables will be able to "talk" to each other. 

Schema: refers to the database structure.

Data migration is the process of transferring data between computer storage types or file formats. It is a key consideration for any system implementation, upgrade, or consolidation. Data migration is usually performed programmatically to achieve an automated migration, freeing up human resources from tedious tasks.

What is SQL (Structured Query Language): allows you to use C.R.U.D. functionality in databases. The language for relational databases. 

Database →  Book
Tables → Pages
Columns  →  Paragraphs
Data →  Words

columns → field AND row →  entry

Further Reading: 
https://eggerapps.at/postico/ AND Setup/Installation Tutorial: http://www.dancorman.com/knex-your-sql-best-friend/ 

Data Models: One-to-one databases:  https://en.wikipedia.org/wiki/One-to-one_(data_model)
And Many-to-many databases:  https://en.wikipedia.org/wiki/Many-to-many_(data_model)

*** 
Postgres/PostgreSQL
Postgres: a database management system.

psql: the terminal for working with postgres and working with sql and databases, do things with the command line.  Interface used from terminal to interacts with postgres

PostgreSQL and Postgres Reference Commands: 

install postgresql ← brew install postgresql

update Xcode if needed  ← xcode-select —install

checks to see if psql is running  ← brew services list

install postgres ← npm install pg

start postgres ← ls -hal /usr/local/var/postgres/

stop postgres  ← brew services stop postgresql

create a blank db ← createdb first_db

get help in postgres ← psql —help 

get out of psql ← /q 

shows all db's ← /db

list all databases  ← /l

will connect to a db ← /c

will list out all tables / describes /shows  ← /d

shorthand for localhost:  ← ///

Note: 
Order and naming conventions for SQL/Postgresql/Knex.js: order matters with multiple tables, because knex will run them in that order) For example it goes from left to right in alphabetical order. Particular columns will be names 01_A to make sure they are pushed all the the left. 

Note: Build the routes and require in the queries as opposed to building out the queries in the routes themselves. (better for readability) 

Note: While in psql if it shows - vs =, the - means that you are still writing the query and a ; is still needed.

***

