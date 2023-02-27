
Updates (or creates, if they do not exist) API specs and paths in Atlan from an OpenAPI (v3) definition.

Expects an OpenAPI JSON specification file, accessible via URL.

Two variables are expected to run the loader:

- `API_SPEC_URL` providing the URL to the JSON specification. For instance, for the Swagger pet store example this would be: `https://petstore3.swagger.io/api/v3/openapi.json`.
- `API_NAME` providing a unique name for the connection under which you want to store the API assets for this specification. For example, this could be something like `public` or `test`.

The OpenAPISpecLoader will attempt to process the spec in an idempotent way:

- Only updating assets that already exist
- Creating any assets that do not yet exist
- However, note that it will not currently _delete_ assets that no longer appear in the spec (feel free to extend the sample with this, if needed!)
