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

### `src/DataFrame` — `Axiom.BCL.DataFrame`
R-like tabular DataFrame built on `Axiom.BCL.Csv` (references `../Csv/Csv.axproj`).
A DataFrame value is represented as `(Tuple (Vec Str) (Vec (Vec Str)))`:
`field 0` = ordered column names (header), `field 1` = data rows (row-major text cells).
All manipulation operations return new independent DataFrames (input is not mutated).

Public AXIOM API:
- Constructors / CSV IO: `df_new`, `df_from_table`, `df_from_csv`, `df_from_csv_delim`,
  `df_from_csv_text`, `df_from_csv_text_delim`, `df_to_table`, `df_to_csv`, `df_to_csv_delim`,
  `df_to_csv_text`, `df_to_csv_text_delim`
- Shape / metadata: `df_nrow`, `df_ncol`, `df_colnames`, `df_rows`, `df_col_index`, `df_has_col`
- Access: `df_col`, `df_col_by_name`, `df_row`, `df_cell`, `df_cell_by_name`
- Typed columns: `df_col_f64`, `df_col_f64_by_name`, `df_col_int`, `df_col_int_by_name`
- Numeric summaries: `df_col_sum_f64`, `df_col_mean_f64`, `df_col_min_f64`, `df_col_max_f64`
- Manipulation: `df_select`, `df_drop_col`, `df_rename_col`, `df_mutate_col`, `df_mutate_f64`,
  `df_filter`, `df_arrange_f64`, `df_arrange_str`, `df_head`, `df_slice_rows`
- Grouping: `df_group_count`, `df_group_mean_f64`

Build:
```bash
axc build bcl/src/DataFrame/DataFrame.axproj
```
Outputs `bcl/src/DataFrame/bin/Axiom.BCL.DataFrame.{ll,obj,lib}` (automatically builds the referenced CSV static library if needed).

Demo/test projects: `demo/DataFrameAxiom/DataFrameDemo.axproj` (AXIOM library referencing this project)
and `demo/VbDataFrameDemo/VbDataFrameDemo.vbproj` (VB.NET consumer testing DataFrame operations on
`demo/bezdekIris.csv`).

### `src/Stats` — `Axiom.BCL.Stats`
AXIOM-only statistics library built on `Axiom.BCL.DataFrame` (which references `Axiom.BCL.Csv`).
Implements descriptive statistics, Student's t distribution p-values (Lanczos log-gamma +
regularized incomplete beta), t-tests (one-sample, two-sample Student/pooled, Welch unequal
variance, paired, and generic dispatch), Benjamini-Hochberg FDR adjusted p-values, and
DataFrame/CSV group helpers.

Public AXIOM API:
- Descriptive: `stats_mean`, `stats_variance` (sample, n-1), `stats_sd`
- Special functions: `stats_lgamma`, `stats_betacf`, `stats_betai`
- p-values: `stats_t_pvalue_two_sided(t, df)`, `stats_t_pvalue_one_sided(t, df)` (upper tail)
- t-tests (return `(Tuple F64 F64 F64)` = t, two-sided p, df):
  `stats_t_test_one_sample(xs, mu0)`, `stats_t_test_student(a, b)` (equal variance/pooled),
  `stats_t_test_welch(a, b)` (unequal variance), `stats_t_test_ind(a, b, equal_var)`,
  `stats_t_test_paired(a, b)`
- Multiple testing: `stats_fdr_bh(pvalues)` — Benjamini-Hochberg adjusted p-values in input order
- DataFrame/CSV helpers: `stats_t_test_df_groups(df, value_col, group_col, group_a, group_b, equal_var)`,
  `stats_t_test_csv_groups(path, value_col, group_col, group_a, group_b, equal_var)`

Build:
```bash
axc build bcl/src/Stats/Stats.axproj
```
Outputs `bcl/src/Stats/bin/Axiom.BCL.Stats.{ll,obj,lib}` (automatically builds the referenced
DataFrame/CSV static libraries if needed).

Demo/test projects: `demo/StatsAxiom/StatsDemo.axproj` (AXIOM library referencing this project and
using DataFrame/CSV APIs on `demo/bezdekIris.csv`) and `demo/VbStatsDemo/VbStatsDemo.vbproj`
(VB.NET consumer verifying t-test statistics/p-values and BH FDR adjusted p-values).
