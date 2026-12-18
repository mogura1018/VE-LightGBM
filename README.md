# Transparent LightGBM predictor

This folder contains the frozen Cohort B research predictor. The core implements
20 raw predictors, fixed preprocessing, 120 explicit decision trees, raw-score
summation, and Platt calibration. Running it does not train or update a model.

## Requirements

* The core, `transparent_lightgbm_predictor.py`, uses only the Python standard
  library. It does not need LightGBM, scikit-learn, NumPy, pandas, or joblib.

* The Excel adapter, `predict_from_input_xlsx.py`, additionally requires
  `openpyxl`: install a version compatible with your Python interpreter using
  `python -m pip install openpyxl`.

* Python 3.10 or later is recommended. The language-only regression checks were
  run with Python 3.12.14; older runtimes were not tested. Use an `openpyxl`
  version compatible with the selected Python interpreter.

## Run the Excel adapter

Keep `input.xlsx`, `predict_from_input_xlsx.py`, and
`transparent_lightgbm_predictor.py` together in this folder.

On Windows, double-click `start.bat`.&#x20;

On Windows, macOS, or Linux, use a Python environment containing `openpyxl`:

```text
cd <path-to-this-folder>
python predict_from_input_xlsx.py
```

Use `python3` in place of `python` if that is the interpreter command on your
system. Input and output paths are resolved relative to the script, not the
terminal's working directory. Once the adapter starts successfully and the output
location is writable, each run overwrites `output.txt`, including input errors.
Dependency/import failures occur before this handler and can leave an older
output in place; the Windows launcher can still open that older file. Check the
console and the `Generated at` timestamp before using the result. Adapter exit
codes are 0 for no failed records, 2 for one or more record-level failures, and 1
for a handled workbook/program-level failure.

## Input workbook

The adapter reads the worksheet named `table1`. Row 1 contains headers; each subsequent nonempty row is one record. Fully empty rows are skipped. Duplicate nonempty headers are rejected. Additional columns are allowed.

Enter numeric values in the units indicated by the field names, without unit
suffixes or a percent sign. The numeric parser accepts an optional leading
`<`, `>`, `≤`, or `≥`, and scientific notation; the comparison symbol is
discarded. Two-character ASCII `<=` and `>=` are not accepted. Boolean values
are not numeric measurements.

Binary inputs may be 0/1 or case-insensitive English synonyms such as yes/no,
true/false, present/absent, or positive/negative. Existing Chinese synonyms remain
accepted for compatibility. Chinese internal identifiers in the Excel adapter
are also retained; they do not change the English user-interface text.

Blank cells, `None`, NaN, and the case-insensitive text markers `NA`, `N/A`,
`NaN`, `None`, `null`, and `<NA>` are missing values. In strict mode, f009, f015,
f020, f032, f040, f056, and f135 must be observed; malformed numeric values and
unknown categories are rejected. Other numeric missing values use the frozen
medians. f133 has an explicit missing category. Numeric clipping bounds, missing
indicators, and category encodings are fixed in the core. The Excel adapter
additionally rejects records with more than 8 missing predictors out of 20.

The workbook is read with `data_only=True`: formula cells use saved cached
results, not a fresh Excel calculation. Use saved numeric values or recalculate
and save the workbook before running the adapter.

## Core API

```python
from transparent_lightgbm_predictor import predict_detailed

# record is a mapping containing all 20 feature IDs or English aliases.
result = predict_detailed(record, strict=True, include_tree_outputs=True)
probability = result["calibrated_probability"]
```

`predict_vector(record)` returns only the calibrated probability.
`strict=False` is a compatibility option that permits frozen fallback behavior
and returns warnings; it does not apply the adapter's 8-missing-input limit.
Warnings identify model predictors by the feature IDs listed above.

## Meaning of the output

The calibrated probability is the model's estimate of clinically adjudicated
G2\=1 among G2/G3 study records. 

The fixed primary high-sensitivity threshold is `0.2316402847863713`; the
secondary Youden threshold is `0.38586092750392803`. Each classification is 1
when the calibrated probability is greater than or equal to its threshold,
otherwise 0. The output also reports the raw LightGBM score and preprocessing
notices. These are research-model outputs, not standalone diagnostic or
treatment recommendations.

##
