This workflow:
* creates a given directory as a workspace
* downloads a Darwin Core Archive from a given URL
* extracts the core file of a Darwin Core Archive to a tab-separated text file
* for each field in a the list of Darwin Core Controlled Value fields (see below), creates a report of counts of distinct values 

The files produced by this workflow are:
* **dwca.zip** - the Darwin Core archive file downloaded from the given URL
* **dwca_extractedoccurrences.txt** - the core file of the downloaded Darwin Core Archive as a TXT file
* **count_[field].csv** - for each Darwin Core Controlled Value field found in the extracted file, a file containing the distinct values and the number of times they appeared in the extracted core file. Files are named 'count_[field].csv', where [field] is the name of the field for which the report is being made.

## References
Workflow configuration file: https://github.com/kurator-org/kurator-validation/blob/master/packages/kurator_dwca/workflows/dwca_assess_controlled_terms.yaml 

Field Value Count Report explanation: https://github.com/kurator-org/kurator-validation/wiki/Field-Value-Count-Report

Field Value Recommendation Report explanation: https://github.com/kurator-org/kurator-validation/wiki/Term-Recommendation-Report

Darwin Core Controlled Value fields (from http://rs.tdwg.org/dwc/terms/index.htm):
* basisOfRecord
* day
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
