Extracts details of all the user accounts configured within an Atlan instance, producing an Excel workbook consisting of 1 worksheet (named _User Details_) with the following columns:

- `GUID` - Unique identifier for the user.
- `Username` - Unique username for the user.
- `First Name` - First name of the user.
- `Last Name` - Last name of the user.
- `Email` - Email address of the user.
- `Verified` - When true, the user's email has been verified.
- `Enabled` - When true, the user is enabled and allowed to log in to Atlan. When false, the user will be prevented from logging in to Atlan.
- `Role` - User roles, including login roles and custom roles emerging from persona associations.
- `Logins` - Number of successful logins by the user account.
- `Last Login` - Timestamp of the last successful login for the user.
- `Groups` - Atlan Groups the user is part of.
- `Personas` - Personas the user is part of, directly and by virtue of group memberships.


To use this reporter as an AWS Lambda function, you can configure the following options (default values are shown, in case you leave any out):

```json
{
  "BATCH_SIZE": "50",
  "FILE_PREFIX": "user-details-report",
  "REGION": "ap-south-1",
  "BUCKET": ""
}
```

- `BATCH_SIZE` defines how many records the API calls attempt to retrieve on each request.
- `FILE_PREFIX` defines what the Excel file's name will start with.
- `REGION` defines the AWS region of the S3 bucket where you want to write the Excel file output.
- `BUCKET` defines the S3 bucket where you want the reporter to store the Excel file output. (Note that there is no default value for this, so this **must** be sent for the utility to run via a Lambda function and produce consumable output — if blank (default) the reporter produces a local Excel file.)