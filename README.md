# axiom-bcl

AXIOM-only BCL (Base Class Library) sources for the AXIOM programming language.
BCL projects are written in AXIOM and compiled as static AXIOM libraries
(`outputType: "staticLibrary"`) that other AXIOM projects reference through their
`.axproj` `references` list. Static AXIOM libraries emit only `.ll` / `.obj` / `.lib`
(no DLL and no VB.NET P/Invoke interop module).

## Projects

### `src/Csv` — `Axiom.BCL.Csv`
CSV table parsing, serialization and file read/write (RFC 4180 style quoting,
escaped quotes, embedded newlines, CRLF/LF, optional custom delimiter Char).

Public AXIOM API:
- `csv_parse(text) -> (Vec (Vec Str))`, `csv_parse_delim(text, delim)`
- `csv_encode(rows) -> Str`, `csv_encode_delim(rows, delim)`, `csv_escape_field(field, delim)`
- `csv_read_file(path) -> (Vec (Vec Str))`, `csv_read_file_delim(path, delim)`
- `csv_write_file(path, rows) -> Unit`, `csv_write_file_delim(path, rows, delim)`
- `csv_row_count(rows)`, `csv_col_count(rows)`, `csv_is_rectangular(rows)`
- `csv_header(rows)`, `csv_data_rows(rows)`, `csv_row(rows, i)`, `csv_cell(rows, r, c)`,
  `csv_column(rows, c)`, `csv_column_index(rows, header_name)`

Build to a static library:
```bash
axc build bcl/src/Csv/Csv.axproj
```
Outputs `bcl/src/Csv/bin/Axiom.BCL.Csv.{ll,obj,lib}`.

Reference from another AXIOM project (`*.axproj`):
```json
{
  "references": [ "../../../bcl/src/Csv/Csv.axproj" ],
  "exports": [ "my_csv_api" ]
}
```
Referenced BCL projects are built automatically when their `.lib` is missing or stale.
File I/O used by the BCL is provided by the standard library (`read_file`, `write_file`,
`file_exists?`).
