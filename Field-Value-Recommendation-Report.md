Field Value Recommendation Reports contain three columns and one row for every distinct value of the field in the source file that can be found in a vocabulary lookup file for that field, and is not already a standard value. The first column is the name of the field in which the value was found. The second column is the recommended standard value to use in place of the value given. The third column signifies whether the recommended standard value has been vetted (1) or not (0).

Following is an example of a Field Value Recommendation Report:
```
sex,standard,vetted
M,male,1
F,female,1
undetermined,unknown,1
male?,in question,1
hembra,female,0
```