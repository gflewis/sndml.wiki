The name of the properties file should be specified on the command line with the `-p` option.

:black_circle: indicates a **required** property.

| :white_circle: | Property                 | Description |
|----------------|:-------------------------|:------------|
| :black_circle: | `servicenow.url`         | URL of the ServiceNow instance; for example: "https://dev00000.service-now.com/" | 
| :black_circle: | `servicenow.username`    | |
| :black_circle: | `servicenow.password`    | |
| :black_circle: | `datamart.url`           | JDBC URL for the target database; for example: "jdbc:mysql://localhost:3306/sndm" |
| :black_circle: | `datamart.username`      | | 
| :black_circle: | `datamart.password`      | |
| :white_circle: | `datamart.schema`        | All target database table names will prefixed with this schema name. Note: this property must be set to blank or omitted for MySQL. For MySQL you must must specify the schema name in the `datamart.url` property as in the above example. |
| :black_circle: | `datamart.dialect`       | References a section in the file `sqltemplates.xml`. Supported values are "mysql", "mssql", "oracle", "oracle2", "postgres" and "sqlite". | 
| :white_circle: | `datamart.schema.servicenow.url` | Used to specify an an alternate ServiceNow instance for table definitions as described in [Using a non admin account] [here](Using a non admin account) |
| :white_circle: | `datamart.schema.servicenow.username` | See above |
| :white_circle: | `datamart.schema.servicenow.password` | See above |
| :white_circle: | `datamart.autocreate` | The default is "true", which causes the application to automatically create tables in the target database whenever it detects that the table is missing. If "false", the application will instead throw an exception if the target table is missing. |
| :white_circle: | `servicenow.limit` | Default is 200. Sets the maximum number of records read per Web Services (**getRecords**) call (except where overridden for a specific table). |
| :white_circle: | <code>servicenow.<i>tablename</i>.limit</code> | Default is `datamart.limit`. Sets the maximum number of records read per Web Services (**getRecords**) call for a specific table. |
| :white_circle: | `servicenow.getkeys_limit` | Sets the maximum number of keys (sys_ids) read per Web Services (**getKeys**) call. If 0 or not specified, then all keys are retrieved in a single call.  This may result in a timeout error for large tables with more than 200,000 rows. |
| :white_circle: | `servicenow.aggregates`  | Default is "false". Set to "true" if the Aggregate Web Services plug-in is installed, thereby allowing the application to verify that the number of retrieved keys matches the expected value. |
| :white_circle: | `servicenow.compression` | Default is "true". Set to "false" to disable GZIP compression of HTTP responses. |
| :white_circle: | `servicenow.timeout`     | Used to set an HTTP response timeout in milliseconds. |