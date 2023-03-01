
Updates (or creates, if it does not exist) metadata about tabular assets: databases, schemas, tables, and columns.

By default, unless overridden through the `FILENAME` environment variable, the loader will try to read from a file named `atlan-documentation-template.xlsx` in the directory in which it is run.

Expects a sheet in the Excel workbook named `Tablular Assets`, with the following header columns (row 2):

- Connector: name of the connector (must be a valid Atlan connector type)
- Connection Name: name of the connection
- Database Name: name of the database
- Schema Name: name of the schema
- Container Name: name of the container (table, view, etc) object
- Container Type: type of the container (Table, View or MaterialisedView)
- Column Name: name of the column
- Column Data Type: a SQL-style data type — for example, VARCHAR(30) or DECIMAL(3,5)
- Primary Key?: if true, indicates this column is a primary key (blank means false)
- Foreign Key?: if true, indicates this column is a foreign key (blank means false)

Special interpretation of the common columns:

- Owner Users: when a row defines a connection, these will be set as the connection admins.
- Owner Groups: when a row defines a connection, these will be set as connection admins. Furthermore, if the group name starts with `$` then it will be interpreted as a role (for example `$admin` is for "All Admins").

Note: if no owners at all are listed in the spreadsheet, `$admin` ("All Admins") will be used as the default for connection admins.
