## Unique Term Value Counts workflow

This workflow [1]:
* downloads a Darwin Core Archive from a URL
* extracts the core file of a Darwin Core Archive to a tab-separated text file
* extracts distinct values and their record counts for each field in a set of fields from the text file
* writes the distinct value lists to report files

The report files have the following pattern for the file name:

[term name]-count-report-[UUID].txt

where term name is the name of the field for which the report is being made, and UUID is a unique identifier for the workflow run. All reports for a given workflow will share the same UUID.

The content of the report files is explained at https://github.com/kurator-org/kurator-validation/wiki/Unique-Term-Value-Count-Report.

## References
[1] https://github.com/kurator-org/kurator-validation/blob/master/packages/kurator_dwca/workflows/dwca_term_values.yaml 