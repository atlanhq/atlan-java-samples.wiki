
Extracts counts of the number of Slack conversations tracked against each asset, producing an Excel workbook consisting of 1 worksheet with the following columns:

- `Qualified name` — the unique name of the asset
- `Type` — the type of the asset
- `Name` — the name of the asset
- `Slack` — the number of discussions through Slack linked to this asset
- `Link` — a link to the asset in Atlan

To use this reporter as an AWS Lambda function, you can configure the following options (default values are shown, in case you leave any out):

```json
{
  "BATCH_SIZE": "50",
  "FILE_PREFIX": "slack-discussion-report",
  "REGION": "ap-south-1",
  "BUCKET": ""
}
```

- `BATCH_SIZE` defines how many records the API calls attempt to retrieve on each request.
- `FILE_PREFIX` defines what the Excel file's name will start with.
- `REGION` defines the AWS region of the S3 bucket where you want to write the Excel file output.
- `BUCKET` defines the S3 bucket where you want the reporter to store the Excel file output. (Note that there is no default value for this, so this **must** be sent for the utility to run via a Lambda function and produce consumable output — if blank (default) the reporter produces a local Excel file.)
