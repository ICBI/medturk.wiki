To upload a clinical note set, you need to prepare patients' notes in JSON (Javascript Object Notation). As an example, one patient file should look like the following:

```
{
    "id": "1", 
    "records": [
        {
            "date": "2010-06-23", 
            "id": 1, 
            "note": "Nelly is a 5-year-old caucasian female diagnosed with Neuroblastoma. She has a second cancer. "
        }, 
        {
            "date": "2010-07-29", 
            "id": 4, 
            "note": "Nelly is a 5-year-old Caucasian female diagnosed with solid tumor in the nerve cells. Neuroblastoma is a solid cancerous tumor that begins in the nerve cells outside the brain of infants and young children. It can start in the nerve tissue near the spine in the neck, chest, abdomen, or pelvis, but it most often begins in the adrenal glands. The adrenal glands are located on top of both kidneys and make hormones that help control body functions, such as heart rate and blood pressure.She has a second cancer. "
        },
        {
            "date": "2010-08-06", 
            "id": 6, 
            "note": "Nelly is a 5-year-old Caucasian female diagnosed with Neuroblastoma. Neuroblastoma is a solid cancerous tumor that begins in the nerve cells outside the brain of infants and young children. It can start in the nerve tissue near the spine in the neck, chest, abdomen, or pelvis, but it most often begins in the adrenal glands. The adrenal glands are located on top of both kidneys and make hormones that help control body functions, such as heart rate and blood pressure.She has a second cancer. "
        }
    ]
}
```


The structure is simple. It contains two keys: **id** and **records**. 

```
id: contains the patient id as given in your EHR (electronic health record) system
records: contain a list of records
```

Each record should have three key/value pairs: **date**, **id**, and **note**

```
date: is the date associated with the clinical note
id: is the record id as given by the EHR system
note: is free text and is of course, the clinical note
```

It is recommended to save the file with a name such as **patient_id.json**. So in this example, the file would be saved as **1.json**. This file then contains all clinical notes specific to one patient. A collection of these files can be grouped into a directory and saved in the **datasets** directory of medTurk. The name of this directory will be identified in the drop down list entitled **Source** when creating a clinical note dataset in medTurk.