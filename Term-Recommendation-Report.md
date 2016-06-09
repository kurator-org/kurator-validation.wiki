Term Recommendation reports contain one row for every distinct value in the source file for which a change to is recommended.consist of the following fields:
* verbatim - a distinct value of the term found in the source file and in the corresponding vocabulary
* standard - the recommended value for the value in the 'verbatim' column. Note: if the value of the field 'check' is 1, an empty standard value signifies that the recommendation is to leave the original field blank.
* checked - 1 if the verbatim value has been vetted in the vocabulary. Note: standard values are not recommended as substitutions for the verbatim value if checked is 0.
* error - an optional textual explanation of what is wrong with the verbatim value
* misplaced - 1 if the value has meaning that is not appropriate for the term in which it is found
* incorrectable - 1 if the value in the verbatim field can not be unambiguously assigned a single standard value
* source - the authority from which the standard value is derived
* comment - further information about the recommendation
