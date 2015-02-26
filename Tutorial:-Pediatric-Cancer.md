In this tutorial, we use simulated data to investigate cancer diagnoses for 100 children. Suppose you're interested if children were diagnosed with leukemia or neuroblastoma.

## Step 1: Adding Curators
Here, we assume no curators have been added. To add one, click **Add Curator** under the Admin Page. You'll see the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/add_curator.png)

Let's add a curator with:
<br/>
<br/>
**Email:** *curator@example.edu*
<br/>
**Password:** *password*
<br/>

By default, a curator will not have admin privileges. Let's close this dialog box.


## Step 2: Upload Clinical Note Set
We need to upload the clinical note set for these 100 children (this simulated dataset is made available with medTurk). In the Admin page, click **Add Clinical Note Set**. You may enter an optional description and a required name. Let's use the following:

<br/>
<br/>
**Name:** *curator@example.edu*
<br/>
**Password:** *Contains clinical notes for 100 simulated pediatric cancer patients*
<br/>

Select *pediatric_cancer* from the Source dropdown. See screenshot below:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/create_curator.png)

To add your own clinical note set, see: [Uploading a Clinical Note Set](https://github.com/ICBI/medturk/wiki/Uploading-a--Clinical-Note-Set). After this set is uploaded, you'll see the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/data_upload.png)

It reports the date/time this dataset was uploaded, how many patients it contains, and the ability to edit (e.g., change description) or delete. The status of *Active* means it's ready for use.

## Step 3: Creating a Questionnaire
Our next step is to construct a questionnaire containing the questions we wish to ask on this clinical note set. To do this, click **Create New Questionnaire**. You will see the following page:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/questionnaire.png)


To add a new question:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/questionnaire_editor.png)

The completed questionnaire will look like the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/final_questionnaire.png)

[TODO: Show how to create questions]

## Step 4: Creating a Data Application
Finally, we want to apply our questionnaire to our clinical note set. We refer to this as an *application* or app for short. To create an app, click **Create New Application**.

![alt tag](https://github.com/ICBI/medturk/blob/master/images/application.png)

You need to also assign curators to this particular application.

## Step 5: Gathering Data
Now that the application is underway, let's take the role of a curator. Logout and login back in using the credentials of **curator@example.edu**. Once we login, we will see something like the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/answer.png)

You may not see the same question. That's because medTurk randomly distributes questions. This helps prevent curators from being assigned the same question.

There's also another way to answer questions, and that's through the Bulk Answer page.

![alt tag](https://github.com/ICBI/medturk/blob/master/images/bulk_answer.png)

## Downloading the Data
At any point, you may download the data by...

![alt tag](https://github.com/ICBI/medturk/blob/master/images/download_click.png) 

You'll receive a .csv file in your Downloads folder. Upon opening the file, you'll see something like the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/data.png)