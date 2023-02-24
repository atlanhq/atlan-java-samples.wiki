This repository houses samples of using the [Atlan Java SDK](https://developer.atlan.com/sdks/java/).

Currently, these cover:

- [Loaders](Loaders.md) — import metadata into Atlan, both net-new and by enriching existing assets
- [Reporters](Reporters.md) — extract or report on metadata in Atlan

These are based on common functionality to read and write from Excel files (based on [Apache POI](https://poi.apache.org/)),
and to integrate with AWS S3 to enable them to run as Lambda functions.