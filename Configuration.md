The name of the properties file should be specified on the command line with the `-p` option.

:black_circle: indicates a **required** property.

| :white_circle: | Property                | Description |
|----------------|:------------------------|:------------|
| :black_circle: | `servicenow.url`        | URL of the ServiceNow instance | 
| :black_circle: | `servicenow.username`   | |
| :black_circle: | `servicenow.password`   | |
| :white_circle: | `servicenow.aggregates` | Should be set to "true" if the Aggregate Web Services plug-in is installed, and "false" if not installed |
| :black_circle: | `datamart.url`          | JDBC URL for the target database; for example: "jdbc:mysql://localhost:3306/sndm" |
| :black_circle: | `datamart.username`     | | 
| :black_circle: | `datamart.password`     | |
| :white_circle: | `datamart.schema`       | Causes all databases table names to be prefixed with the specified schema name |
| :black_circle: | `datamart.dialect`      | References a section in the file `sqltemplates.xml`. Possible values are "mysql", "mssql", "oracle", "oracle2", and "postgres" | 
| :white_circle: | `datamart.schema.servicenow.url` | Used to specify an an alternate ServiceNow instance for table definitions as described [here](Using a non admin account)
| :white_circle: | `datamart.schema.servicenow.username` | See above
| :white_circle: | `datamart.schema.servicenow.password` | See above

| :white_circle: | `datamart.autocreate` | The default value is "true", which causes SNDML to automatically create tables in the target database whenever it detects that the table is missing. If "false", SNDML will instead throw an exception if the target table is missing.

