
Updates (or creates, if it does not exist) metadata about all assets in Atlan: glossaries, categories, terms, databases objects, business intelligence objects, object store objects, and so on.

This uses the same Excel workbook extracted by the [[EnrichmentReporter|EnrichmentReporter]], composed of 4 sheets:

- `Glossary enrichment` containing details of all glossaries, specifically:

	- `Glossary Name`: the name of the glossary. This uniquely identifies a glossary, so if changed you will create a new glossary rather than updating an existing one.

- `Category enrichment` containing details of all categories
- `Term enrichment` containing details of all terms
- `Asset enrichment` containing details of all other assets

By default, unless overridden through the `FILENAME` environment variable, the loader will try to read from a file named `atlan-enrichment.xlsx` in the directory in which it is run.

The following fields are common to all sheets:

- `Description`: is a system-level description, which is a fallback if no user description is provided.
- `User Description`: is a user-entered description, typically via the user interface. It takes precedence over the description.
- `Owner Users`: is a comma-separated list of usernames for the owners of the asset.
- `Owner Groups`: is a comma-separated list of the group names for the owners of the asset.
- `Certificate`: is the certificate to apply to the asset — one of `VERIFIED`, `DRAFT`, or `DEPRECATED`.
- `Certificate Message`: is an optional message to associate with the certificate.
- `Announcement`: is the type of announcement to apply to the asset — one of `information`, `warning`, or `issue`.
- `Announcement Title`: is a subject line for the announcement.
- `Announcement Message`: is a more detailed message to associate with the announcement.
- `README`: is content to use for the README of the asset. This should be written as HTML code.

And these are unique to each sheet:

- `Glossary enrichment`
	- `Glossary Name`: the name of the glossary. This uniquely identifies a glossary, so if changed you will create a new glossary rather than updating an existing one.
- `Category enrichment`
	- `Glossary Name`: the name of the glossary the category is within. This must exist, so if you want to add a category to a new glossary, make sure the glossary itself is defined on the `Glossary enrichment` sheet.
	- `Category Path`: the hierarchical location of the category. This should be `@`-separated starting with the top-level ancestor's name down to the name of this category. For example, a 4-level deep category would be written as `Ancestor Name@Grandparent Name@Parent Name@Category Name`. The loader will process in multiple passes to ensure ancestors are created before children, but make sure there are separate rows in the sheet for each ancestor. (In this example you would need a row for `Ancestor Name`, another row for `Ancestor Name@Grandparent Name`, another for `Ancestor Name@Grandparent Name@Parent Name`, and finally one for `Ancestor Name@Grandparent Name@Parent Name@Category Name`.)
- `Term enrichment`
	- `Glossary Name`: the name of the glossary the term is within. This must exist, so if you want to add a term to a new glossary, make sure the glossary itself is defined on the `Glossary enrichment` sheet.
	- `Term Name*`: the name of the term itself. This, combined with the glossary name, uniquely identifies a term, so if changed you will create a new term rather than updating an existing one.
	- `Categories`: a comma-separated list of the category paths this term is organized within. These follow the same format as the `Category Path` field in the `Category enrichment` worksheet, and must exist (make sure any you use here are defined first in the `Category enrichment` sheet).
	- `Classifications`: a comma-separated list of the names of the classifications you want to _directly_ apply to the asset. This should not include propagated classifications, so if you are producing the spreadsheet from the [[EnrichmentReporter|EnrichmentReporter]] make sure the `DIRECT_CLASSIFICATIONS_ONLY` option is set to `true`.
	- There are also separate columns for relationships between terms.
		- These will be processed in a second pass over the worksheet, so you do not need to worry about dependencies or the order of your rows. Just ensure that any terms you reference here are defined in their own row somewhere in this worksheet.
		- In all cases these should be written as `Term Name@Glossary Name`, since you can have relationships between terms across glossaries.
		- `Related Terms`: a comma-separated list of the terms that should be related to this term.
		- `Recommended Terms`: a comma-separated list of the terms that are preferred to this term.
		- `Synonyms`: a comma-separated list of the terms that have the same meaning as this term.
		- `Antonyms`: a comma-separated list of the terms that have an opposite meaning to this term.
		- `Translated Terms`: a comma-separated list of this terms translated terms.
		- `Valid Values For`: a comma-separated list of the terms this term is a valid value for.
		- `Classifies`: a comma-separated list of the terms this term classifies.

All other fields (the various created / updated maintenance details) are ignored, as they are managed by Atlan itself and cannot be overridden. (This is to ensure the validity of auditing details.)
