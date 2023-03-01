
Extracts metadata about assets and their enrichment, producing an Excel workbook consisting of 4 worksheets:

- `Asset enrichment` contains details about all non-glossary assets that fit the filter criteria (see below)
- `Glossary enrichment` contains details about each of the glossaries
- `Category enrichment` contains details about each of the categories, across all glossaries
- `Term enrichment` contains details about each term, across all glossaries

To filter the assets to include in the `Asset enrichment` worksheet, you must choose one of the following criteria:

- `GROUP` will include all assets that have at least one group owner defined
- `CLASSIFICATION` will include all assets that are assigned a specified classification
- `PREFIX` will include all assets whose qualifiedName starts with a specified string

Field-level assets (like database columns) will only be counted rather than individually listed in the output.

To use this reporter as an AWS Lambda function, you can configure the following options (default values are shown, in case you leave any out):

```json
{
  "FILTER_BY": "GROUP",
  "CLASSIFICATION": "(name of classification to filter by)",
  "PREFIX": "(qualifiedName prefix to filter by)",
  "INCLUDE_FIELD_LEVEL": "false",
  "DIRECT_CLASSIFICATIONS_ONLY": "false",
  "DELIMITER": ",",
  "BATCH_SIZE": "50",
  "FILE_PREFIX": "enrichment-report",
  "REGION": "ap-south-1",
  "BUCKET": ""
}
```

- `FILTER_BY` defines how you want to filter the non-glossary assets:
    - `GROUP` will only report on assets that have a group owner defined.
    - `CLASSIFICATION` will only report on assets with a specific classification.
    - `BY_PREFIX` will only report on assets whose qualifiedName starts with a provided prefix.
- `CLASSIFICATION` defines which classification you want to report on (only assets with this classification will be included in the report). Note that this only has any effect when `FILTER_BY` is set to `CLASSIFICATION`.
- `PREFIX` defines the string that all assets' qualifiedNames must start with to be reported. Note that this only has any effect when `FILTER_BY` is set to `PREFIX`.
- `INCLUDE_FIELD_LEVEL` specifies whether to include details of field-level assets like columns (true). By default (false), the reporter will only report on container-level objects (such as tables) and summarize field-level details.
- `DIRECT_CLASSIFICATIONS_ONLY` specifies whether to include only direct classifications on each asset (true). By default (false), all classifications — both direct and propagated — are listed for each asset. If you are using this for migration purposes, you would want to set this to `true`.
- `DELIMITER` defines the character to use to separate values in multi-valued cells (like assigned terms, classifications). If you anticipate the default comma (`,`) to appear in any of these multi-valued objects' names, you should change this to some other character.
- `BATCH_SIZE` defines how many records the API calls attempt to retrieve on each request.
- `FILE_PREFIX` defines what the Excel file's name will start with.
- `REGION` defines the AWS region of the S3 bucket where you want to write the Excel file output.
- `BUCKET` defines the S3 bucket where you want the reporter to store the Excel file output. (Note that there is no default value for this, so this **must** be sent for the utility to run via a Lambda function and produce consumable output — if blank (default) the reporter produces a local Excel file.)

Note: the details extracted by this reporter can also be loaded back into Atlan from the same spreadsheet using the [[EnrichmentLoader|EnrichmentLoader]].
