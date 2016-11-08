This workflow:
* creates a given directory as a workspace
* takes a CSV or TXT file as input
* takes a file name for the vocabulary as input
* takes an output file format ('csv' or 'txt') as input
* field list
* creates the vocabulary file with fields for the original value, the standard values, and vetted. Add the distinct values of the combination of fields in the field list to the file and leaves standard and vetted empty.

The files produced by this workflow are:
* **[input file name]** - the chosen input file
* **[vocabulary file name]** - the name of the vocabulary file to be created. See https://github.com/kurator-org/kurator-validation/wiki/Vocabulary-File-Structure

## References
Workflow configuration file: https://github.com/kurator-org/kurator-validation/blob/master/packages/kurator_dwca/workflows/vocabulary_maker.yaml

