# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Encode integer components of composite keys without quotes, including tabular-section `LineNumber`.
- Preserve the created document's `Ref_Key` as `ODataError.created_ref` when a subsequent posting request raises an OData error.

### Changed

- Clarify that `Query.iterate()` uses `top()` as a page size, and document HTTP `412` and the result of creating and posting a document.

## [0.6.0] - 2026-09-02

### Added

- Atom/XML codec for 1C:Enterprise 8.3.5: `Infobase(..., format="json" | "atom" | "auto")`. Default stays JSON so existing callers are unchanged.
- `format="atom"` sends `$format=atom`, `Accept: application/atom+xml`, and writes Atom `<entry>` bodies with `DataServiceVersion: 3.0` / `MaxDataServiceVersion: 3.0`.
- `format="auto"` still *requests* JSON. If the response is Atom (Content-Type or a `<feed>` / `<entry>` / `<m:error>` / `<?xml` body), it is parsed into the same dicts as JSON (`value`, `odata.count`).
- Atom `<m:error>` fills `ODataError.internal_code` the same way as JSON `odata.error`. `@odata.bind` on writes stays JSON-only (those keys are skipped on Atom).

### Changed

- Docs state the 8.3.5 limits honestly: Atom does not add `$skip` / `$inlinecount` / `iterate` / `count` / `any` / `all` / presentations / `$expand` to that platform.

## [0.5.1] - 2026-09-02

### Changed

- Docs: split English (`README.md`) and Russian (`README.ru.md`). PyPI long description (`README.pypi.md`) includes both languages separately.

## [0.5.0] - 2026-09-02

### Added

- Presentation helpers: `presentation("Контрагент")` → `Контрагент____Presentation`, `ALL_PRESENTATIONS` (`*____Presentation`). `query(select=["Ref_Key", "Description"])` joins with a comma. `query(presentations=True)` appends `*____Presentation` (`$select=*, *____Presentation` when values are also selected).
- Tabular-section filters: `F("Товары").any(F("Цена") > 10000)` / `.all(...)` emit OData 3.0 `Товары/any(d: d/Цена gt 10000)`. Module-level `any_()` / `all_()` (do not shadow builtins).
- Write helpers: `odata_bind("Catalog_Организации", guid)`, `bind_field("Организация", ...)`, `base64_data("Файл")` → `Файл_Base64Data`.
- `Infobase(..., data_load_mode=False)` and per-call `data_load_mode=True` on `create` / `edit` / `replace` / `delete` (and `Document.create` / `edit`) send `1C_OData-DataLoadMode: true` on POST/PATCH/PUT/DELETE only.
- Richer `$metadata` parse (stdlib XML, no codegen): EntityType keys, properties, navigation names. `Infobase.entity_type_for_set("Catalog_Товары")` resolves EntitySet → EntityType; parsed model is cached after the first metadata fetch.
- `Enumeration` (read-only, like `DocumentJournal`). `CalculationRegister.recalculation()` / `.base()` → functions `Recalculation` / `Base` (`Condition`, `MainRegisterDimensions`, `BaseRegisterDimensions`, `ViewPoints`).
- `EntitySet.url()` builds the collection/query URL without sending a request.
- `ODataError.internal_code` from `odata.error.code` / `error.code` when present. HTTP 404/403/412 still map to `EntityNotFound` / `AccessDenied` / `ConcurrencyError`.

## [0.4.0] - 2026-09-02

### Added

- Entity types: `BusinessProcess` (`start` → POST `Start`, optional `RoutePoint`), `Task` (`execute` → POST `ExecuteTask`), `CalculationRegister` (`schedule_data` / `actual_action_period` → `ScheduledData` / `ActualActionPeriod`), `ChartOfCharacteristicTypes`, `ChartOfCalculationTypes`.
- `Infobase.entity_sets()` and `has_entity_set()` parse EntitySet names from `$metadata` (cached). No typed-class codegen.
- Filter helpers `isof()` and `cast()` emit OData 3.0 text (`isof(Field, 'Edm.String')`).

## [0.3.0] - 2026-09-02

### Added

- Filter DSL: `F("Цена") > 1000`, `&` / `|` / `~`, and `startswith` / `endswith` / `substringof` / `contains`.
- `Query` builder (`where` / `build`) on every entity set. `query(odata_filter=str)` still works.
- `Page` wrapper for collection responses (`value`, `count` from `$inlinecount`).
- `EntitySet.iterate()` pages with `$top` / `$skip` until a short or empty page.
- `EntitySet.count()` via `$top=0&$inlinecount=allpages`.
- `Infobase(debug=True)` or `debug=callable`: method, decoded URL, status, milliseconds. Authorization is not logged. `last_url` / `last_status` on the client.
- Typed errors: `EntityNotFound` (404), `AccessDenied` (403), `ConcurrencyError` (412), still subclasses of `ODataError`.
- `if_match=` on `edit` / `replace` / `delete` sends `If-Match` (1C `DataVersion`).
- Entity types: `AccountingRegister` (Balance / Turnovers / BalanceAndTurnovers), `ChartOfAccounts`, `DocumentJournal` (query/get), `Constant`, `ExchangePlan`.

### Changed

- `EntitySet.query()` returns a `Page` (still mapping-compatible with the raw JSON).
- Package version 0.3.0. CI runs ruff and mypy in addition to pytest.

## [0.2.1] - 2026-08-24

### Added

- RLS `allowedOnly`, `$inlinecount`, `$metadata`, composite keys, GitHub Actions.

## [0.1.2] - 2025-05-15

Initial PyPI release of the async 1C OData client.

[0.6.0]: https://github.com/itsuppartem/python_1c_odata/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/itsuppartem/python_1c_odata/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/itsuppartem/python_1c_odata/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/itsuppartem/python_1c_odata/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/itsuppartem/python_1c_odata/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/itsuppartem/python_1c_odata/compare/v0.1.2...v0.2.1
[0.1.2]: https://github.com/itsuppartem/python_1c_odata/releases/tag/v0.1.2
