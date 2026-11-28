# Data

The North Dakota production data loads from [kylejones200/datasets](https://github.com/kylejones200/datasets);
the URLs are in [`config.yaml`](../config.yaml). Both files are built from the
[North Dakota Industrial Commission](https://www.dmr.nd.gov/oilgas/mprindex.asp) monthly production reports.

| config key | Dataset | Used by |
|------------|---------|---------|
| `map_snapshots` | [nd-production-map-snapshots](https://github.com/kylejones200/datasets/tree/main/oil-gas/nd-production-map-snapshots): every reporting well each January from 2016 plus the latest month, with `Cumulative_Oil` | `bakken sweet-spot` |
| `well_sample` | [nd-production-well-sample](https://github.com/kylejones200/datasets/tree/main/oil-gas/nd-production-well-sample): well-month panel for 500 Bakken wells from 2016-01 | `bakken panel`, `bakken production` |

Place only the optional local file here (not committed):

| File | Used by | Source |
|------|---------|--------|
| `Bakken2018_Excel_Well_Workbook.xlsx` | `bakken workbook` | Bakken 2018 Excel Well Workbook (IHS / state well header export) |
