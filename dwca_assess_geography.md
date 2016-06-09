## Assess Geography Workflow

This workflow [1]:
* downloads a Darwin Core Archive from a URL
* extracts the core file of a Darwin Core Archive to a tab-separated text file
* extracts distinct values of a geography combinations from the text file
* writes the distinct combinations of geography to change to a report file
* writes the recommended geography changes for input records to a report file

The artifacts produced by this workflow are:
* the Darwin Core archive file downloaded from the URL provided
* the core file of the downloaded archive as a TSV file
* a Geography Recommendation Report [2] with file name of the form geog_recommendation_report_[UUID].txt
* a Geography Row Recommendation Report [3] with file name of the form geog_row_recommendation_report_[UUID].txt

## References
[1] https://github.com/kurator-org/kurator-validation/blob/master/packages/kurator_dwca/workflows/dwca_assess_geography.yaml

[2] https://github.com/kurator-org/kurator-validation/wiki/Geography-Recommendation-Report

[3] https://github.com/kurator-org/kurator-validation/wiki/Geography-Row-Recommendation-Report