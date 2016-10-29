## :warning: This page is currently under construction

## Overview

This Quick Start Guide assumes that you are using MySQL. For other databases you will need to use a different JAR file anmd make adjustments to the properties file.

## Initial Setup

### 1) Download JAR file

For MySQL you will need the JAR file sndml-n.n.n-mysql.jar which can be found in sndml-n.n.n-bin.zip which can downloaded from the [releases](../releases). 


### 2) Install and Configure your database

You will require database account with <tt>CREATE TABLE</tt> role. Verify that your user has create table capability by typing in these two commands:

~~~~
SQL> create table foo (bar varchar2(10), primary key(bar));

Table created.

SQL> drop table foo;

Table dropped.
~~~~


### 3) Configure ServiceNow Web Services access

If you are testing this application using a [public demo sandbox][] instance, then you can use the  username <tt>admin</tt> with the password <tt>admin</tt>.   Otherwise you will need to ensure that Web Services  are enabled for your instance and you will need to create a role and a user for the application.

[public demo sandbox]: https://wiki.servicenow.com/index.php?title=ServiceNow_Public_Demo_Sandbox

1. Create a role named <tt>datapump</tt>.  The role must contain the following roles:
    - soap_query
2. Grant the <tt>datapump</tt> role read access to the following tables:
    - sys_db_object
    - sys_dictionary
3. Ensure that the <tt>datapump</tt> role has read access to any tables you intend to replicate. Be sure to check for field level Access Controls which could interfere with operation.
4. Create a ServiceNow user named <tt>soap.datapump</tt>. The password will be specified in the [<tt>datapump.properties</tt>](datapump.properties) file. 
5. The time zone for <tt>soap.datapump</tt> should be set to **GMT** as described here: http://servicenowsoap.wordpress.com/2013/05/11/time-zones/

### 5) Create datapump.properties

Create a text file named <tt>datapump.properties</tt> with seven lines as follows.   Provide your ServiceNow and Oracle connection parameters. The <tt>oracle2</tt> dialect from [sqltemplates.xml] is recommended since it is the most thoroughly tested. 

    servicenow.url=https://dev00000.service-now.com/
    servicenow.username=admin
    servicenow.password=admin
    datamart.url=jdbc:mysql:mysqlhostname
    datamart.username=scott
    datamart.password=tiger
    datamart.schema=SNDML
    datamart.dialect=mysql

### 6) Create a simple script

Create a file named <tt>load_location.txt</tt>  with a single line as follows:

    load cmn_location

### 7) Execute the DataPump

    :::sh
    java -jar servicenow-sql-pump.jar -p datapump.properties -f load_location.txt

At this point the application should create a table named <tt>cmn_location</tt> in your Oracle database, and copy into it the contents of the ServiceNow <tt>cmn_location</tt> table. If you run the application a second time it will detect that the  Oracle table already exists. It will match field names between the ServiceNow and Oracle tables, and update or insert records using <tt>sys_id</tt> . 

If you have gotten this far successfully, then proceed to [Script Syntax] to read about more script files.

