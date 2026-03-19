# Workflow Design (UiPath + Excel)

## End-to-End Flow

1. **Initialize Paths & DataTables**
   - `in_InputPath = Data/Input/RawData.csv`
   - `out_ProcessedPath = Data/Output/ProcessedData.xlsx`
   - `out_SummaryPath = Data/Output/SummaryReport.xlsx`
   - `out_ExceptionPath = Data/Output/Exceptions.xlsx`

2. **Extract Data**
   - Use `Read CSV` (or `Read Range` if source is `.xlsx`) into `dtRawData`.

3. **Transform & Validate**
   - Required fields: `RecordID`, `Region`, `Amount`, `CreatedDate`, `Status`.
   - Validation rules:
     - `Amount` must be numeric and `>= 0`.
     - `CreatedDate` must parse to a valid date.
     - `Status` should be one of: `Open`, `Closed`, `Pending`.

4. **Route Records**
   - Valid rows -> `dtProcessed`
   - Invalid rows -> `dtExceptions` (include `ErrorReason` column)

5. **Build Summary Tables**
   - **By Region**: sum of `Amount`, count of records.
   - **By Category**: sum of `Amount`, count of records.
   - **By Status**: count of records.
   - **Overall KPI**: total rows, valid rows, invalid rows, total amount.

6. **Write Reports**
   - `ProcessedData.xlsx`: full cleaned dataset.
   - `SummaryReport.xlsx` sheets:
     - `KPI`
     - `ByRegion`
     - `ByCategory`
     - `ByStatus`
   - `Exceptions.xlsx`: invalid rows + reason.

7. **Error Handling & Logging**
   - Wrap the main flow in `Try Catch`.
   - Use `Log Message` for start/end and row counts.
   - In `Catch`, write exception details to a log file/sheet.

## Key Variables

- `dtRawData` (`DataTable`)
- `dtProcessed` (`DataTable`)
- `dtExceptions` (`DataTable`)
- `dtSummaryByRegion` (`DataTable`)
- `dtSummaryByCategory` (`DataTable`)
- `dtStatusSummary` (`DataTable`)
- `totalAmount` (`Decimal`)

## Suggested VB.NET Expressions

- Parse decimal safely:
  - `If(Decimal.TryParse(row("Amount").ToString, amountValue), amountValue, -1D)`
- Date validation:
  - `DateTime.TryParse(row("CreatedDate").ToString, parsedDate)`
- Status whitelist:
  - `allowedStatuses.Contains(row("Status").ToString.Trim)`

## Optional Enhancements

- Add chart creation in Excel for region/category trends.
- Add incremental load using `CreatedDate >= lastRunDate`.
- Add email distribution with report attachments.
