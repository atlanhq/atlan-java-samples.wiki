<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2023 Atlan Pte. Ltd. -->

This package provides examples to ingest metadata into Atlan, each in an idempotent manner:

- [[EnrichmentLoader|EnrichmentLoader]] updates (or creates, if it does not exist) metadata about all assets, as extracted by the [[EnrichmentReporter|EnrichmentReporter]].
- [[DocumentationTemplateLoader|DocumentationTemplateLoader]] updates (or creates, if it does not exist) metadata about tabular assets (databases, schemas, tables, columns), object store assets (accounts, buckets, objects), and the lineage between them.
- [[OpenAPISpecLoader|OpenAPISpecLoader]] updates (or creates, if it does not exist) metadata about API assets — specs and paths — from an OpenAPI JSON specification. (Note that unlike the other loaders, this does not use a spreadsheet but the OpenAPI JSON specification directly.)

Most rely on an input spreadsheet that has certain columns predefined. The name of these columns is the critical piece to use, their order in the spreadsheet is irrelevant.

In all cases, these columns names must be the _second_ row of the spreadsheet. The first row is ignored, and can therefore be used to give any groupings or instructions to users you want _above_ the fixed set of column names.

You can find the template, with some example values pre-populated, at the root of the repository in [atlan-documentation-template.xlsx](https://github.com/atlanhq/atlan-java-samples/blob/main/atlan-documentation-template.xlsx), or online in [Google Sheets](https://docs.google.com/spreadsheets/d/1dXctObINfZY9NEOeKKzNqvMyD9cdRc2bXHKZBcCnzXc/edit?usp=sharing).

Each of the loaders shares a general set of columns as follows, which apply to all assets in Atlan:

- Description: a basic explanation of that asset (usually 1-sentence)
- Certificate: a certificate for the asset (`VERIFIED`, `DRAFT` or `DEPRECATED`)
- Certificate Message: an optional message to associate with the certificate
- Announcement: an announcement for the asset (`information`, `warning` or `issue`)
- Announcement Title: a subject line to associate with the announcement
- Announcement Message: a detailed message to associate with the announcement
- Owner Users: a pipe-delimited list of Atlan usernames who should be owners for this asset
- Owner Groups: a pipe-delimited list of Atlan group names who should be owners for this asset
- Classifications: a pipe-delimited list of the human-readable names of any classifications that should be added to this asset

Note: any classifications listed must already exist in Atlan, and will always be appended to any existing classifications on the asset (rather than replacing existing classifications on the asset)

Providing values for these columns is optional in all cases — none of these are mandatory for creating or updating an asset in Atlan.

Finally, any cell that expects a boolean value can be provided any of the following, case-insensitive, to mean `true`:

- `X`
- `Y`
- `YES`
- `TRUE`

# Configuring the loaders to run locally

You can run the loaders locally on any machine with network access to your Atlan tenant.

When run in this mode, the loaders will read the input Excel files locally on the machine running the loader. (Or in the case of loaders that access network resources, like the OpenAPISpecLoader, your local machine will do all of the network calls.)

A Gradle task is defined for each loader (using the name of the loader), so the easiest way to run them is from the command-line:

```shell
$ ./gradlew EnrichmentLoader
```

So if you want to change any of the settings, you can simply prepend the command with the environment variables:

```shell
$ FILENAME="my-own-filename.xlsx" ./gradlew EnrichmentLoader
```

## API token and URL

By default, the loader looks at environment variables for the API token and URL to run against:

- `ATLAN_API_KEY` for the API token
- `ATLAN_BASE_URL` for the URL of the Atlan tenant

## File to load

- For the Excel-based loaders, the spreadsheet will be read from the directory where the loader is run. The filename can be given through the `FILENAME` environment variable, but each loader also has a default (see each loader for its default).
- For the OpenAPISpecLoader, your local machine must have network access to the URL where the JSON specification is hosted, as well as your Atlan tenant.

## Logging

By default, only messages at `INFO` and above will be logged (to the console). You can change this level
by modifying the `main/resources/logback.xml` to give:

- more detail (`DEBUG` will log every API request and response, including their full payloads)
- less detail (`WARN` will only print warnings and errors, `ERROR` only errors).

----
License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/),
Copyright 2023 Atlan Pte. Ltd.
