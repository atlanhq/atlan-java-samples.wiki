
Extracts metadata about assets and their enrichment, producing an Excel workbook consisting of 4 worksheets:

- `Asset enrichment` contains details about all non-glossary assets that fit the filter criteria (see below)
- `Glossary enrichment` contains details about each of the glossaries
- `Category enrichment` contains details about each of the categories, across all glossaries
- `Term enrichment` contains details about each term, across all glossaries

To filter the assets to include in the `Asset enrichment` worksheet, you must choose one of the following criteria:

- `GROUP` will include all assets that have at least one group owner defined
- `CLASSIFICATION` will include all assets that are assigned a specified classification

Field-level assets (like database columns) will only be counted rather than individually listed in the output.

To use this reporter as an AWS Lambda function, you can configure the following options (default values are shown, in case you leave any out):

```json
{
  "FILTER_BY": "GROUP",
  "CLASSIFICATION": "(name of classification to filter by)",
  "BATCH_SIZE": "50",
  "FILE_PREFIX": "enrichment-report",
  "REGION": "ap-south-1",
  "BUCKET": ""
}
```

- `FILTER_BY` defines how you want to filter the non-glossary assets. `GROUP` will only report on assets that have a group owner defined, while `CLASSIFICATION` will only report on assets with a specific classification.
- `CLASSIFICATION` defines which classification you want to report on (only assets with this classification will be included in the report). Note that this only has any effect when `FILTER_BY` is set to `CLASSIFICATION`.
- `BATCH_SIZE` defines how many records the API calls attempt to retrieve on each request.
- `FILE_PREFIX` defines what the Excel file's name will start with.
- `REGION` defines the AWS region of the S3 bucket where you want to write the Excel file output.
- `BUCKET` defines the S3 bucket where you want the reporter to store the Excel file output. (Note that there is no default value for this, so this **must** be sent for the utility to run via a Lambda function and produce consumable output — if blank (default) the reporter produces a local Excel file.)

You can configure the reporters to run via a Lambda function in AWS. This approach will allow you to schedule
the reporter to run on whatever frequency you prefer using the AWS Lambda Trigger workflow in Atlan.

When run in this mode, the reporter will write the output Excel files into an S3 bucket of your choice.
