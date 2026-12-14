# Configuration

All options live under `nowo_controller_kit` in your config.

## default_route

**Type:** `string`  
**Default:** `homepage`

Route name used when `redirectToReferer()` has no valid `Referer` header (missing, empty, or path does not match any route in your application).

Example:

```yaml
nowo_controller_kit:
    default_route: app_home
```

Use the same name you use in `redirectToRoute('app_home')` or in your routing configuration.

## downloads

Defaults of `DownloadResponseTrait::csvDownload()` and `jsonDownload()`. Each call can override them with an explicit argument; a controller that does not extend `AbstractController` uses the built-in defaults below.

| Key | Type | Default | Role |
| --- | --- | --- | --- |
| `downloads.no_store` | `bool` | `false` | Send `Cache-Control: no-store, private` (exports with secrets or personal data) |
| `downloads.csv.delimiter` | `string` | `,` | One single-byte field delimiter (`,`, `;`, a tab); a double quote or a line break is rejected |
| `downloads.csv.bom` | `bool` | `true` | Write the UTF-8 byte order mark first (Excel then reads the file as UTF-8) |

Example (European spreadsheets, private exports):

```yaml
nowo_controller_kit:
    downloads:
        no_store: true
        csv:
            delimiter: ';'
            bom: true
```

Container parameters: `nowo_controller_kit.downloads.no_store`, `nowo_controller_kit.downloads.csv_delimiter`, `nowo_controller_kit.downloads.csv_bom`.

## Runtime settings (REQ-RUNTIME-004)

**None DB-capable; every setting is env-only, so the bundle has no settings port, no Instance Settings section and no
`runtime_settings` option.** This is the documentation-only path of REQ-RUNTIME-004 (rule 6).

The bundle is a set of controller traits, argument resolvers and response classes, not a service with a configuration
object: the traits read the four options below from container **parameters** (`AbstractController::getParameter()`),
and a controller trait has no service to inject a settings port into. The parameters are fixed when the container is
built, so they cannot follow a database value; each one has an explicit per-call argument instead.

| Key | Type | Default | Secret | Env-only | Why env-only |
| --- | --- | --- | --- | --- | --- |
| `default_route` | string | `homepage` | no | yes | names a route of the host (wiring); a route that does not exist must fail the build, not a request |
| `downloads.no_store` | bool | `false` | no | yes | **security control**: `Cache-Control: no-store, private` keeps exports with secrets or personal data out of shared caches; it must not be switchable by whoever edits settings |
| `downloads.csv.delimiter` | string | `,` | no | yes | read from a container parameter by a trait (no service to ask per use); a host that needs a runtime value passes `csvDownload(delimiter: ...)` from its own store, which always wins over the parameter |
| `downloads.csv.bom` | bool | `true` | no | yes | same: container parameter read by the trait; `csvDownload(bom: ...)` per call |

The bundle owns no secret and makes no outbound request.
