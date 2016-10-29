If you use SNDML with a non-admin ServiceNow account, then you must ensure that you have configured your ServiceNow Access Controls to grant read access to to all tables and columns that you intend to replicate.  In addition, in order to generate table definitions, SNDML requires read access to the `sys_db_object` and `sys_dictionary` tables.  

Certain older versions of ServiceNow contain a defect which causes `sys_dictionary.glide_internal_type` to not be returned in Direct Web Services calls, even if access controls have been created to grant the necessary access.  The workaround is to use an account with admin role.

However, you may not want to use an admin account when pointing SNDML to your production ServiceNow instance. For this reason SNDML allows you to specify two separate ServiceNow instances.  You can pull the schema definitions from a sub-production instance (using an account with admin role) while pulling the data from your production instance (using an account without admin role).  This requires you to specify six parameters in the configuration file as follows.

* `servicenow.url` - Production ServiceNow URL for data retrieval
* `servicenow.username` - Account without *admin* role
* `servicenow.password`
* `datamart.schema.servicenow.url` - Sub-production ServiceNow URL for schema retrieval
* `datamart.schema.servicenow.username` - Account with *admin* role 
* `datamart.schema.servicenow.password`

An alternate method is to manually create the tables in the target database. If SNDM encounters a table of the same name in the target database, it will match columns based on their name.  Any columns which cannot be matched will not be loaded.