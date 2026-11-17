# CAU Diagnostics Validator - CodeMie package

One agent, one common data source, one data source per state.

| File | Load into CodeMie as | Content |
|---|---|---|
| `agent_system_prompt.md` | Agent system prompt | Role, worksheet format, checks L1-L5, known patterns, report format |
| `OCP-CAU-COMMON.csv` | Data source `OCP-CAU-COMMON` | 518 records: match codes, multistate factor tables |
| `OCP-CAU-PA.csv` | Data source `OCP-CAU-PA` | 2,518 records: LCM, algorithms, loss costs, ZIP-territory, PA factor tables, test instructions, state rules |
| `tests/PA_golden_example.md` | not loaded | Expected validation result for `PACAUDiagnostics.pdf`, to test the agent |

Both CSV files share one layout: `state, record_type, key, title, text, source`. Each row is one self-contained record; `text` holds the content.

## Adding a state
Create `OCP-CAU-<STATE>.csv` with the same columns and record types and attach it to the agent. The prompt and the common file do not change.

## Updating
A file is replaced as a whole. The first row of each file (`record_type = manifest`) carries the version, sources and known limits.

## Not verified
Nothing in this package has been loaded into CodeMie. How CodeMie splits CSV rows into chunks and how well it retrieves these records must be checked on the first upload. Some `text` fields are long (up to about 7,000 characters).
