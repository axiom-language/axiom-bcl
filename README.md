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

### `src/Tensor` — `Axiom.BCL.Tensor`
TensorFlow-like tensor library written entirely in AXIOM (no VB interop). Provides immutable
FP64 and FP32 tensor objects with identical operator suites, NumPy/TensorFlow-style
trailing-axis broadcasting and deterministic traps on invalid shapes/indices.

Representation:
- `F64Tensor = (Tuple (Vec Int) (Vec F64))` and `F32Tensor = (Tuple (Vec Int) (Vec F32))`
  as `[shape, flat row-major data]`. Rank-0 tensors are scalars (empty shape, one value).
- Every operator returns a new tensor and copies shape/data (functional semantics).

Public AXIOM API (each name exists with `_f64` and `_f32`, e.g. `tensor_f64_matmul` /
`tensor_f32_matmul`):
- Creation: `new(shape, values)`, `zeros`, `ones`, `full`, `scalar`, `vector`, `eye(n)`,
  `arange(start, stop, step)`, `from_rows(rows)`
- Metadata / cast: `shape`, `ndim`, `size`, `dtype` (`"F64"`/`"F32"`), `to_vec`, `item`,
  `tensor_f64_to_f32`, `tensor_f32_to_f64`
- Binary (broadcasting): `add`, `sub`, `mul`, `div`, `maximum`, `minimum`, `pow`
- Unary / activations: `neg`, `abs`, `sqrt`, `exp`, `log`, `sin`, `cos`, `square`,
  `reciprocal`, `relu`, `sigmoid`, `tanh`, `softmax` (last axis, max-subtracted)
- Linear algebra: `matmul` (rank-2), `dot` (rank-1 -> rank-0), `transpose` (reverses axes),
  `reshape` (supports one `-1` dimension)
- Reductions: `reduce_sum`, `reduce_mean`, `reduce_max`, `reduce_min`, `reduce_prod`
  (all-element -> rank-0); `sum_axis`, `mean_axis`, `max_axis`, `min_axis` (remove axis,
  negative axes allowed)
- Indexing: `at(indices)` (negative indices allowed), `slice(starts, sizes)`, `row(i)`,
  `concat(other, axis)`
- Comparison: `all_equal`, `all_close(rtol, atol)`

Build:
```bash
axc build bcl/src/Tensor/Tensor.axproj
```
Outputs `bcl/src/Tensor/bin/Axiom.BCL.Tensor.{ll,obj,lib}` (the library is independent
of the CSV/DataFrame/Stats BCL layers).

Demo/test projects: `demo/TensorAxiom/TensorDemo.axproj` (AXIOM library referencing this
project and exporting VB-friendly wrappers plus an AXIOM selfcheck) and
`demo/VbTensorDemo/VbTensorDemo.vbproj` (VB.NET consumer verifying creation, broadcasting,
elementwise/unary ops, matmul, transpose/reshape, reductions, slicing/concat, softmax,
broadcast bias + MLP forward pass, and FP32 rounding semantics).

### `src/KMeans` — `Axiom.BCL.KMeans`
Tensor-based K-Means clustering built on `Axiom.BCL.Tensor` (`references: ["../Tensor/Tensor.axproj"]`).
Squared distances are computed by tensor broadcasting (`reshape X [n 1 d]`, centroids `[1 k d]`,
subtract, square, `sum_axis 2` -> `[n k]`); centroid updates use column masks and `sum_axis`/scaling;
initialization is k-means++ with a deterministic LCG PRNG seeded by the caller.

Public AXIOM API:
- `kmeans_dist2(x, centroids) -> F64Tensor [n k]`
- `kmeans_assign(x, centroids) -> (Vec Int)` labels (argmin distance per row)
- `kmeans_inertia(x, centroids, labels) -> F64` (sum of squared distances)
- `kmeans_kmeanspp_init(x, k, seed) -> F64Tensor [k d]`
- `kmeans_update_centroids(x, labels, k, old_centroids) -> F64Tensor [k d]` (empty clusters keep old centroid)
- `kmeans_fit_tensor(x, k, max_iters, seed)` and `kmeans_fit(x_flat, n, d, k, max_iters, seed)`
  return `(Tuple (Vec Int) (Vec F64) F64 Int)` = (labels, centroids flat row-major, inertia, iterations)
- `kmeans_predict_tensor(x, centroids) -> (Vec Int)`, `kmeans_predict(x_flat, n, d, centroids_flat, k) -> (Vec Int)`

Traps on invalid ranks/shapes, `k` outside `[1, n]`, empty input, `max_iters < 1`, mismatched lengths,
and out-of-range labels.

Build:
```bash
axc build bcl/src/KMeans/KMeans.axproj
```
Outputs `bcl/src/KMeans/bin/Axiom.BCL.KMeans.{ll,obj,lib}`.

Demo/test projects: `demo/KMeansAxiom/KMeansDemo.axproj` (reads `demo/bezdekIris.csv` through
`Axiom.BCL.DataFrame`/`Csv`, exposes fit/predict/purity APIs) and
`demo/VbKMeansDemo/VbKMeansDemo.vbproj` (VB.NET checks WCSS recomputation, assignment optimality,
purity, prediction consistency, determinism and k=2/k=3 inertia ordering; reported inertia 78.8514,
purity 0.8933 for k=3).

### `src/Mlp` — `Axiom.BCL.Mlp`
Tensor-based multilayer perceptron built on `Axiom.BCL.Tensor` (`references: ["../Tensor/Tensor.axproj"]`).
Architecture: input `[batch, in_dim]` -> dense W1/b1 -> hidden activation (0 = tanh, 1 = sigmoid) ->
dense W2/b2 -> softmax. Loss is softmax cross-entropy; training is full-batch gradient descent via
backpropagation using tensor matmul/transpose/broadcast arithmetic. Deterministic Xavier-uniform
initialization seeded by the caller.

Model value: `MlpModel = (Tuple F64Tensor F64Tensor F64Tensor F64Tensor Int)` = `(W1, b1, W2, b2, hidden_act)`.
Public AXIOM API:
- `mlp_model_init(in_dim, hidden_dim, out_dim, hidden_act, seed) -> MlpModel`
- `mlp_w1`, `mlp_b1`, `mlp_w2`, `mlp_b2`, `mlp_hidden_act` accessors
- `mlp_forward_logits(model, x)`, `mlp_predict_proba(model, x)`
- `mlp_one_hot(labels, classes) -> F64Tensor`
- `mlp_cross_entropy(probs, y) -> F64`, `mlp_loss(model, x, y) -> F64`
- `mlp_predict(model, x) -> (Vec Int)`, `mlp_accuracy(model, x, labels) -> F64`
- `mlp_train_step(model, x, y, lr) -> MlpModel`, `mlp_fit(model, x, y, epochs, lr) -> MlpModel`

Build:
```bash
axc build bcl/src/Mlp/Mlp.axproj
```
Outputs `bcl/src/Mlp/bin/Axiom.BCL.Mlp.{ll,obj,lib}`.

Demo/test projects: `demo/MlpTensorAxiom/MlpTensorDemo.axproj` (reads `demo/bezdekIris.csv` via
DataFrame, standardizes features with tensor ops, stratified 120/30 split, trains/evaluates MLP and
returns metrics/confusion data) and `demo/VbMlpTensorDemo/VbMlpTensorDemo.vbproj` (VB.NET checks XOR
selfcheck, loss decrease, accuracy, confusion matrix, probability normalization/argmax and determinism;
4->16 tanh->3, 600 epochs, lr 0.5, seed 42 reaches ~98.3% train / ~96.7% test accuracy on the 120/30 split).

## C/C++ headers and release publishing

Every `library` / `staticLibrary` AXIOM project generates a C/C++ header
`<outputDirectory>/<outputName>.h` alongside its `.lib` (disable with
`"generateHeader": false`, or override the path with `"headerFile"`). The header has an
include guard, `#include <stdbool.h>` / `<stdint.h>`, `extern "C"` guards for C++ and
declares each exported C ABI symbol (`axm_fn_<name>`) with exact C parameter/return types:
`Int`/`I64` -> `int64_t`, `F64` -> `double`, `F32` -> `float`, `Bool` -> `bool`,
`Char`/`Ordering` -> `int32_t`, `Str` -> `const char*` (UTF-8), `(Arr F64)` -> `double*`,
and dynamic heap values (`Tuple`, `Vec`, `List`, `Set`, `Map`, `Opt`, `Res`, `Ref`,
closures, handles, `Bytes`, tensor/DataFrame objects) -> opaque `void*`.

Publish all BCL static libraries and their headers to the distribution folders:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\publish-bcl.ps1
```

The script clears each `bcl/src/*/bin` output directory, rebuilds every BCL project in
reference order with `axc`, copies generated `*.h` headers to `dist/include` and the
corresponding `.lib` archives to `dist/lib`. Optional parameters: `-Axc <path-to-axc.exe>`,
`-IncludeDir <dir>`, `-LibDir <dir>`.

Example C usage (`dist/include/Axiom.BCL.Tensor.h` + `dist/lib/Axiom.BCL.Tensor.lib`):

```c
#include "Axiom.BCL.Tensor.h"

int main(void) {
    void* t = axm_fn_tensor_f64_scalar(2.5);
    double v = axm_fn_tensor_f64_item(t);
    void* s = axm_fn_tensor_f64_arange(1.0, 5.0, 1.0);
    double sum = axm_fn_tensor_f64_item(axm_fn_tensor_f64_reduce_sum(s));
    return (v == 2.5 && sum == 10.0) ? 0 : 1;
}
```
