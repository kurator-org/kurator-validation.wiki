Geography Row Recommendation reports contain one row for every row in the source file for which at least one change to a geography field is recommended. The report consists of the following fields:
* {original fields} - all of the fields of the source file are maintained with their verbatim values
* recommendedgeography - a string composed of the values of the following fields separated by '|'
* new_continent - the recommended value for continent
* new_country - the recommended value for country
* new_countryCode - the recommended value for counryCode
* new_stateProvince - the recommended value for stateProvince
* new_county - the recommended value for county
* new_municipality - the recommended value for municipality
* new_waterBody - the recommended value for waterBody
* new_islandGroup - the recommended value for islandGroup
* new_island - the recommended value for island

Note: The values in the columns with labels beginning with 'new_' are the values that are recommended for those terms regardless of whether they were correct in the source. Thus, the verbatim value might already match the recommended value for any given term, but at least one of them will be different on each row.

