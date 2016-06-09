Geography Recommendation reports contain one row for every distinct combination of geography fields in the source file for which at least one change to a geography field is recommended. The report consists of the following fields:
* geogkey - a distinct value of the 'key' created from the verbatim values of the Darwin Core geography terms (see below and [1]) in the source file and in the geography vocabulary
* checked - 1 if the verbatim value has been vetted in the vocabulary. Note: standard values are not recommended as substitutions for the verbatim value if checked is 0.
* incorrectable - 1 if the value in the verbatim field can not be unambiguously completed
* continent
* country
* countryCode
* stateProvince
* county
* municipality
* waterBody
* islandGroup
* island
* error - an optional textual explanation of what is wrong with the verbatim value
* comment - further information about the recommendation
* higherGeographyID - an identifier for the geography key in the vocabulary file

## References
[1] http://rs.tdwg.org/dwc/terms/index.htm#locationindex