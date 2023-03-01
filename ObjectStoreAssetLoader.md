
Updates (or creates, if it does not exist) metadata about object store assets: accounts, buckets, and objects.

By default, unless overridden through the `FILENAME` environment variable, the loader will try to read from a file named `atlan-documentation-template.xlsx` in the directory in which it is run.

Expects a sheet in the Excel workbook named `Object Store Assets`, with the following header columns (row 2):

- Connector: name of the connector (must be a valid Atlan connector type)
- Connection Name: name of the connection
- Account Name: name of the ADLS account (only used for ADLS assets)
- Bucket Name: name of the bucket (or container, for ADLS)
- Bucket ARN: unique Amazon Resource Number (ARN), required for an AWS bucket
- Object Name: name of the object
- Object ARN: unique Amazon Resource Number (ARN), required for an AWS object
- Object Path: (optional) the path to the object, used as the `objectKey`
- Object Size: (optional) the size of the object, in bytes
- Content Type: (optional) the content type of the object, for example `text/csv`

Special interpretation of the common columns:

- Owner Users: when a row defines a connection, these will be set as the connection admins.
- Owner Groups: when a row defines a connection, these will be set as connection admins. Furthermore, if the group name starts with `$` then it will be interpreted as a role (for example `$admin` is for "All Admins").

Note: if no owners at all are listed in the spreadsheet, `$admin` ("All Admins") will be used as the default for connection admins.
