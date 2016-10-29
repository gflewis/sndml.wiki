## :warning: This page is currently under construction

## Overview

This Quick Start Guide assumes that you are using a personal Developer instance of ServiceNow with admin role, and a MySQL. For other databases you will need to use a different JAR file and make adjustments to the properties file.

## Initial Setup

### 1) Download JAR file

For MySQL you will need the JAR file sndml-n.n.n-mysql.jar which can be found in sndml-n.n.n-bin.zip which can downloaded from the [Releases directory](../releases). This JAR file contains a bundled JDBC driver for the MySQL database.

### 2) Configure database access

Create a database named "sndm" and ensure that you are using MySQL credentials that allow you to create tables. Use the following to statements to verify connectivity.

    create table sndm.foo (bar varchar(10), primary key(bar));
    drop table sndm.foo;

### 3) Create sndm.properties file

Create a text file named `sndm.properties` with seven lines as follows.  Provide your ServiceNow and MySQL connection parameters. 

    servicenow.url=https://dev00000.service-now.com/
    servicenow.username=admin
    servicenow.password=admin
    datamart.url=jdbc:mysql:localhost
    datamart.username=admin
    datamart.password=tiger
    datamart.schema=sndm
    datamart.dialect=mysql

### 4) Create a simple script

Create a file named `load_location.txt`  with a single line as follows:

    load cmn_location

### 5) Run the script

    java -jar sndm-n.n.n-mysql.jar -p sndm.properties -f load_location.txt

At this point the application should create a table named `cmn_location` in your MySQL database, and copy into it the contents of the ServiceNow `cmn_location` table. If you run the application a second time it will detect that the SQL table already exists. It will match field names between the ServiceNow and SQL tables, and update or insert records using `sys_id`. 

If you have gotten this far successfully, then proceed to [Script Syntax] to read about more script files.

