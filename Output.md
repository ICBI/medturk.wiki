An output file from a medTurk application contains 8 columns and a column for each tag in the questionnaire. Below is a screenshot from such output:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/data.png)

**Patient id**

The patient id as found in the clinical note set. This should be the patient id used internally in order to identify this patient for further analysis.

**medTurk Patient id**

The patient id medTurk uses. Can be ignored. Useful for troubleshooting.

**Question Id**

The question id medTurk assigned to this question. Can be ignored. 

**Question**

The question text read by the curator when answering this question. 

**Answer**

The answer given by the curator.

**Date**

If question frequency is of type *multiple*, then every this field contains the date/time as given in the clinical note. Useful for temporal analysis.

**Answered Date**

The date/time the curator answered.

**Answered By**

The name of the curator (i.e., their user id)

**Tag Columns**
In addition, there will be a column for each tag found in the questionnaire. If the question had the particular tag, it will receive a value of '1'. Otherwise, '0'.