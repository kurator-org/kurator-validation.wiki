This workflow:
* creates a given directory as a workspace
* takes a CSV or TXT file as input
* takes an output file name as input
* takes an output file format ('csv' or 'txt') as input
* downloads vocabulary lookup files from https://github.com/kurator-org/kurator-validation/tree/master/packages/kurator_dwca/data/vocabularies.
* extracts the core file of a Darwin Core Archive to a tab-separated text file
* for each field in a the list of Darwin Core Controlled Value fields (see below), creates a report of counts of distinct values 
* for each field in a the list of Darwin Core Controlled Value fields (see below), creates a report of recommended values for values that are not standard.

The files produced by this workflow are:
* **[input file name]** - the chosen input file
* **count_[field].csv** - for each Darwin Core Controlled Value field found in the extracted file, a file containing the distinct values and the number of times they appeared in the extracted core file.
* **recommended_[field].csv** - for each Darwin Core Controlled Value field found in the extracted file for which recommendations could be found, a file containing the recommendations to standardize values in that field.
* **vocab_[field].txt** - for each Darwin Core Controlled Value field found in the extracted file, a file containing the lookup file to use for standardizing that field.

## References
Workflow configuration file: https://github.com/kurator-org/kurator-validation/blob/master/packages/kurator_dwca/workflows/dwca_controlled_term_assessor.yaml

Field Value Count Report explanation: https://github.com/kurator-org/kurator-validation/wiki/Field-Value-Count-Report

Field Value Recommendation Report explanation: https://github.com/kurator-org/kurator-validation/wiki/Field-Value-Recommendation-Report

Darwin Core Controlled Value lookup files: https://github.com/kurator-org/kurator-validation/tree/master/packages/kurator_dwca/data/vocabularies

Darwin Core Controlled Value fields (from http://rs.tdwg.org/dwc/terms/index.htm):
* basisOfRecord (http://rs.tdwg.org/dwc/terms/index.htm#basisOfRecord)
* day (http://rs.tdwg.org/dwc/terms/index.htm#day)
* disposition
* establishmentMeans
* geodeticDatum
* georeferenceVerificationStatus
* identificationQualifier
* identificationVerificationStatus
* language
* license
* lifeStage
* month
* nomenclaturalCode
* nomenclaturalStatus
* occurrenceStatus
* organismScope
* preparations
* reproductiveCondition
* sex
* typeStatus
* taxonRank
* taxonomicStatus
* type
