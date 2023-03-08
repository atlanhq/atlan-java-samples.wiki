<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2023 Atlan Pte. Ltd. -->

This package provides examples to extract metadata from Atlan:

- [[EnrichmentReporter|EnrichmentReporter]] extracts metadata about assets and their enrichment
- [[SlackDiscussionReporter|SlackDiscussionReporter]] extracts counts of the Slack discussions linked to each asset in Atlan
- [[UserReporter| UserReporter]] extracts details of users configured in Atlan

These can be run:

- Through an AWS Lambda function, which can be scheduled to run periodically from within Atlan. Each run will produce a timestamped Excel file into an S3 bucket of your choice.
- Locally on your workstation. Each run will produce a timestamped Excel file in the directory where you run the code on your workstation.

(Detailed instructions for running the reporters in either mode are listed below the description of each reporter.)

# Configuring the reporters to run through AWS Lambda

## Build the package

To build the package for deployment into a Lambda function, from a cloned copy of this repository run:

```shell
./gradlew buildZip
```

This will create a `atlan-java-samples-1.0-SNAPSHOT.zip` file under the `build/distributions` directory.

## Create Lambda function

Create a new Lambda function (from scratch) in your AWS account, with the following:

- Runtime of **Java 11 (Corretto)**
- Upload the `atlan-java-samples-1.0-SNAPSHOT.zip` file as the **Code source** for the function
- Change the *Handler* for the **Runtime settings** to the class of the report you want the Lambda to produce:
    - `com.atlan.samples.reporters.EnrichmentReporter` for the enrichment report
- Change the *Configuration* of the function as follows:
    - Increase the **Timeout** to at least 1 minute
    - Add S3 permissions to allow reading and writing to the S3 bucket where you want to store the Excel output
    - Add a policy that allows either an IAM role or user to use the `lambda:InvokeFunction` action on the function
    - Add an environment variable called `ATLAN_API_KEY` to the function, and set its value to your Atlan API token
    - Add an environment variable called `ATLAN_BASE_URL` to the function, and set its value to your Atlan tenant URL (for example, `https://my.atlan.com`)

## Create S3 bucket

Ensure the S3 bucket where you want the results to be stored already exists, before running the Lambda function.
(The reporter will only try to write to an existing bucket, it will **not** attempt to create that bucket if it does
not exist.)

## Create Atlan AWS Lambda Trigger

When [setting up the Lambda trigger in Atlan](https://ask.atlan.com/hc/en-us/articles/6755270200977),
provide:

- the IAM credentials you gave permission to invoke the Lambda function
- the ARN of the Lambda function
- use `$LATEST` as the qualifier for the function

And for the payload, see the specific configuration options listed for each different reporter.

# Configuring the reporters to run locally

You can also run the reporters locally on any machine with network access to your Atlan tenant.

When run in this mode, the reporters will write the output Excel files locally on the machine running
the reporter.

A Gradle task is defined for each reporter (using the name of the reporter), so the easiest way to run them is from the command-line:

```shell
$ ./gradlew EnrichmentReporter
```

So if you want to change any of the settings, you can simply prepend the command with the environment variables:

```shell
$ FILE_PREFIX="my-own-prefix" ./gradlew EnrichmentReporter
```

## API token and URL

By default, the reporter looks at environment variables for the API token and URL to run against:

- `ATLAN_API_KEY` for the API token
- `ATLAN_BASE_URL` for the URL of the Atlan tenant

## File to write

The Excel spreadsheet will be created in the directory where the reporter is run, and will
have a name of the form `<FILE_PREFIX>-yyyyMMdd-HHmmss-SSS.xlsx`, where the `FILE_PREFIX` will
default to a specific name by report type (if unspecified as an environment variable).

## Logging

By default, only messages at `INFO` and above will be logged (to the console). You can change this level
by modifying the `main/resources/logback.xml` to give:

- more detail (`DEBUG` will log every API request and response, including their full payloads)
- less detail (`WARN` will only print warnings and errors, `ERROR` only errors).

----
License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/),
Copyright 2023 Atlan Pte. Ltd.
