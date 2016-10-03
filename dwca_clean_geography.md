## Clean Geography Workflow

This workflow [1]:
* downloads a Darwin Core Archive from a URL
* downloads a Geography lookup files
* extracts the core file of a Darwin Core Archive to a tab-separated text file
* extracts distinct values of a geography combinations from the text file
* writes the distinct values of each higher geography field to value count reports
* writes the recommended geography changes for input records to a report file
* writes an output file that contains updated geography based on the the geography lookup file

The artifacts produced by this workflow are:
* the Darwin Core archive file downloaded from the URL provided
* the core file of the downloaded archive as a TSV file
* the geography lookup files lookup_geography.txt, lookup_country.txt
* a Geography Recommendation Report [2] with file name of the form geog_recommendation_report_[UUID].csv

## References
[1] https://github.com/kurator-org/kurator-validation/blob/master/packages/kurator_dwca/workflows/dwca_clean_geography.yaml

[2] https://github.com/kurator-org/kurator-validation/wiki/Geography-Recommendation-Report

