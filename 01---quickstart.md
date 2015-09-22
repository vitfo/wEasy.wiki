## Quickstart

In this article there is a description of how to quickly start with wEasy.

**You will need following:**

* Git
* Eclipse IDE
* Tomcat
* PostgreSQL

**Step by step description**

1. Create directory on your pc and clone the project to it.
2. Create database and tables: In script directory you will find scripts directory that contains script for creating tables and fills tables with some data. Before running the script create database with name weasy. In this database run the script (create tables).
3. Import cloned project to the Eclipse IDE: Open Eclipse IDE -> File -> Import -> Existing Maven Project -> Next button -> Browse to the directory where you cloned the project -> Finish button.
4. Add correct password for application to connect to the database: In package c.vitfo.database.daoimpl open file DaoImpl.java and set username (by default in PostgreSQL there is postgres login role) and password you set when installing PostgreSQL.
5. Build the application: Right click on the application in Eclipse IDE -> Run As -> Maven install.
6. Deploy application in Eclipse IDE: Windows -> Show View -> Other -> Server -> Servers. Right click in newly opend view -> New -> Server -> Add -> find the location of Tomcat on your pc -> Finish -> Next -> add weasy from Available to Configured -> Finish. Right click on the server in Server view -> Start.
7. Open browser and add following url: http://localhost:8080/weasy.
8. Enjoy.
