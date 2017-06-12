This workflow:
* creates a given directory as a workspace
* takes a CSV or TXT file as input
* takes an output file name as input
* takes an output file format ('csv' or 'txt') as input
* downloads a Darwin Cloud lookup file from https://raw.githubusercontent.com/tucotuco/DwCVocabs/master/kurator/darwin_cloud.txt
* creates a new file with as many field names standardized to Darwin Core as possible
* performs validation of the georeference fields from the input and fills in or transposes missing or inconsistent coordinates using GeoLocate.

The Darwin Core fields required in the input to this workflow (or equivalent fields when the dataset is run through the darwinizer):
* decimalLatitude
* decimalLongitude
* country
* stateProvince
* county
* locality
* waterBody

The files produced by this workflow are:
* **darwinized_file.csv or darwinized_file.txt** - a copy of the input file with field names replaced by standard Darwin Core field names from lookup_darwin_cloud.txt. 
* **lookup_darwin_cloud.txt** - downloaded copy of the Darwin Core field name lookup file
* **event_dates.csv** - a file containing the distinct combination of values of the event date fields in the darwinized version of the input file an the corresponding interpretations of the eventDate
* **dq_report.json** - a comprehensive validation report on the georeference fields in the darwinized version of the input file
* **dq_report.xlsx** - a comprehensive xlsx validation report on the georeference fields in the darwinized version of the input file

## References
Workflow configuration file: https://github.com/kurator-org/kurator-validation/blob/master/packages/kurator_dwca/workflows/file_date_validator.yaml

Darwin Core Controlled Value lookup files: https://github.com/kurator-org/kurator-validation/tree/master/packages/kurator_dwca/data/vocabularies
