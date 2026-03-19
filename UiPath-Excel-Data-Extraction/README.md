# Automated Data Extraction and Reporting (UiPath + Excel)

This starter project gives you a ready-to-build UiPath automation template to:

1. Read raw records from Excel.
2. Clean and validate the data.
3. Build summary metrics.
4. Generate a formatted report workbook.
5. Export exceptions (invalid/missing values) for review.

## Project Structure

```text
UiPath-Excel-Data-Extraction/
├── project.json
├── Main.xaml
├── Data/
│   ├── Input/
│   │   └── RawData.csv
│   └── Output/
│       └── (generated at runtime)
└── Documentation/
    └── Workflow-Design.md
```

## Prerequisites

- UiPath Studio (Windows)
- Packages:
  - `UiPath.System.Activities`
  - `UiPath.Excel.Activities`
- Microsoft Excel installed (recommended for attended development)

## Build Steps in UiPath Studio

1. Open this folder as a UiPath project.
2. Open `Main.xaml`.
3. Implement the activities described in **Documentation/Workflow-Design.md**.
4. Update file paths if needed.
5. Run the workflow.

## Input File

`Data/Input/RawData.csv` (sample included) has these columns:

- `RecordID`
- `Region`
- `Category`
- `Amount`
- `CreatedDate`
- `Status`

## Expected Outputs

When implemented, the workflow should create:

- `Data/Output/ProcessedData.xlsx`
- `Data/Output/SummaryReport.xlsx`
- `Data/Output/Exceptions.xlsx`

## Recommended Reporting KPIs

- Total records processed
- Total amount
- Amount by region
- Amount by category
- Status distribution
- Invalid record count

## Suggested Next Enhancements

- Add email delivery of `SummaryReport.xlsx`
- Add Orchestrator queue for large-volume processing
- Add retry + centralized logging with `Try Catch` + screenshots
- Add config-driven thresholds from `Config.xlsx`
