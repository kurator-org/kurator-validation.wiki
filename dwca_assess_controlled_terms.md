This is the documentation for the Assess Controlled Vocabularies workflow for Darwin Core Archives.

This workflow:
* downloads a Darwin Core Archive from a URL
* extracts the core file of a Darwin Core Archive to a tab-separated text file
* extracts from the text file distinct values for each of the Darwin Core fields that have a recommended controlled vocabulary (see list below)
* finds the distinct values for each term that have vetted recommendations in a controlled vocabulary
* writes a report file for each term for which recommendations were found

Darwin Core terms with recommended controlled vocabularies (see http://rs.tdwg.org/dwc/terms/index.htm):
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
