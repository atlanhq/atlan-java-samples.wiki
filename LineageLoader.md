
Updates (or creates, if they do not exist) lineage: processes that can have one or more inputs and produce one or more outputs.

By default, unless overridden through the `FILENAME` environment variable, the loader will try to read from a file named `atlan-documentation-template.xlsx` in the directory in which it is run.

Expects a sheet in the Excel workbook named `Lineage`, with the following header columns (row 2):

- Connector (s): name of the connector for the source asset (must be a valid Atlan connector type)
- Connection (s): name of the connection for the source asset
- Source Asset Type: type of the source asset
- Source Asset: partial or fully-qualified name of the source asset. If you provide a full `qualifiedName` (for example, copied and pasted from Atlan) then the `Connector (s)` and `Connection (s)` columns are ignored. If you provide a partial `qualifiedName` (for example, `db/schema/table`) the connection portion of the qualified name will be looked up using the `Connector (s)` and `Connection (s)` details.
- Orchestrator: name of the software tool or system that orchestrated the process to be represented in lineage. Each unique value in this column will result in an `API` connector in Atlan, in which all lineage processes for that orchestrator will be contained.
- Process ID: unique name of the process that should be represented in lineage. All rows that share the combination of `Orchestrator` and `Process ID` will be combined into a single lineage process (with potentially multiple sources and targets).
- Target Asset: partial or fully-qualified name of the target asset. If you provide a full `qualifiedName` (for example, copied and pasted from Atlan) then the `Connector (t)` and `Connection (t)` columns are ignored. If you provide a partial `qualifiedName` (for example, `db/schema/table`) the connection portion of the qualified name will be looked up using the `Connector (t)` and `Connection (t)` details.
- SQL / Code: (optional) any SQL or other code you want to use to describe in technical detail what occurred within the integration process
- Process URL: (optional) a URL to the integration process itself. This could be to the details of the process running in the orchestrator tool, to a GitHub repository holding the code for this integration process, or to any other arbitrary URL describing the process. 

Note:

- The lineage loader will only create connections and process assets for the orchestrators — the source and target assets (and their connections) must already exist. (If you need these to be created, use the loaders above to first create the source and target assets.)
- The common columns in this sheet (description, certificate, announcement and so on) will all be used to describe the lineage process itself — not the source or target asset(s).
