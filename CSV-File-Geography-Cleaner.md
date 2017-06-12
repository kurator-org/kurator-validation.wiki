This workflow:
* creates a given directory as a workspace
* takes a CSV or TXT file as input
* takes an output file name as input
* takes an output file format ('csv' or 'txt') as input
* downloads a geography lookup file from https://github.com/kurator-org/kurator-validation/tree/master/packages/kurator_dwca/data/vocabularies
* downloads a country lookup file from https://github.com/kurator-org/kurator-validation/tree/master/packages/kurator_dwca/data/vocabularies
* downloads a Darwin Cloud lookup file from https://github.com/kurator-org/kurator-validation/tree/master/packages/kurator_dwca/data/vocabularies
* creates a new file with as many field names standardized to Darwin Core as possible

* creates a report of counts of distinct values of the combination of higher geography fields
* creates a report of counts of distinct values of the country field
* creates a report of recommended values for geography
* creates a report of geography combinations not found in the geography lookup file
* creates a report of country values not found in the country lookup file
* creates a new occurrences file with the standardized geography incorporated and the original geography save in new fields

The Darwin Core fields required in the input to this workflow (or equivalent fields when the dataset is run through the darwinizer):
* continent
* country
* countryCode
* stateProvince
* county
* municipality
* waterBody
* islandGroup
* island

The files produced by this workflow are:
* **[input file name]** - the chosen input file
* **[output file name]** - a copy of the input file with higher geography fields replaced by standard values from lookup_geography and with original higher geography values copied to new fields with '_orig' appended to the field names.
* **count_country.csv** - the distinct values of the country field and the number of times they appeared in the extracted core file. See https://github.com/kurator-org/kurator-validation/wiki/Field-Value-Count-Report
* **count_geography.csv** - the distinct combination of values of the higher geography fields and the number of times they appeared in the extracted core file. See https://github.com/kurator-org/kurator-validation/wiki/Field-Value-Count-Report
* **darwinized_file.csv or darwinized_file.txt** - a copy of the input file with field names replaced by standard Darwin Core field names from lookup_darwin_cloud.txt. 
* **lookup_country.txt** - downloaded copy of the country lookup file. See https://github.com/kurator-org/kurator-validation/wiki/Vocabulary-File-Structure
* **lookup_darwin_cloud.txt** - downloaded copy of the Darwin Core field name lookup file
* **lookup_geography.txt** - downloaded copy of the geography lookup file
* **new_country.csv** - file containing the country values not found in the country lookup file.
* **new_geography.csv** - file containing the distinct combinations of higher geography not found in the geography lookup file.
* **recommended_geography.csv** - file containing the recommendations to standardize distinct combinations of higher geography. See https://github.com/kurator-org/kurator-validation/wiki/Geography-Recommendation-Report

## References
Workflow configuration file: https://github.com/kurator-org/kurator-validation/blob/master/packages/kurator_dwca/workflows/file_geography_cleaner.yaml

Darwin Core Controlled Value lookup files: https://github.com/kurator-org/kurator-validation/tree/master/packages/kurator_dwca/data/vocabularies
