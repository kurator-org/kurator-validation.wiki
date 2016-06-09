## Assess Controlled Vocabularies workflow

This workflow [1]:
* downloads a Darwin Core Archive from a URL
* extracts the core file of a Darwin Core Archive to a tab-separated text file
* extracts from the text file distinct values for each of the Darwin Core fields that have a recommended controlled vocabulary (see list below)
* finds the distinct values for each term that have vetted recommendations in a controlled vocabulary
* writes a report file for each term for which recommendations were found

The artifacts produced by this workflow are:
* the Darwin Core archive file downloaded from the URL provided
* the core file of the downloaded archive as a TSV file
* a Term Recommendation Report [2] with file name of the form [term name]_standardization_report_[UUID].txt

Darwin Core terms [3] with recommended controlled vocabularies:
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

## References
[1] https://github.com/kurator-org/kurator-validation/blob/master/packages/kurator_dwca/workflows/dwca_assess_controlled_terms.yaml

[2] https://github.com/kurator-org/kurator-validation/wiki/Term-Recommendation-Report

[3] http://rs.tdwg.org/dwc/terms/index.htm
