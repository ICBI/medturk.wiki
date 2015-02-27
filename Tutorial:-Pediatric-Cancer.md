In this tutorial, we use simulated data to investigate cancer diagnoses for 100 children. We are interested if children were diagnosed with leukemia or neuroblastoma.

## Step 1: Adding Curators
We assume no curators have been added to medTurk. To add a curator, click **Add Curator** in the Admin Page. You'll see the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/add_curator.png)

Let's add a curator with the following credentials:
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

Select **pediatric_cancer** from the Source dropdown. See screenshot below:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/create_curator.png)

To add your own clinical note set, see: [Uploading a Clinical Note Set]

(https://github.com/ICBI/medturk/wiki/Uploading-a--Clinical-Note-Set). After this set is uploaded, you'll see the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/data_upload.png)

It reports the date/time this dataset was uploaded, how many patients involved, and its status. The status of **Active** means it's ready for use.

## Step 3: Creating a Questionnaire
Our next step is to construct a questionnaire containing the questions we wish to ask on this clinical note set. To do this, click **Create New Questionnaire**. You will see the following page:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/questionnaire.png)

You can edit the name and the description of the questionnaire by clicking on the **Edit** located in the upper right page. Let's change the name and description as follows:

<br/>
<br/>
**Name:** *Childhood Cancer Questionnaire*
<br/>
**Description:** *Collects information on childhood cancers.*
<br/>

Great. Now let's add our first question. Click on the the **Create Question** button. You'll see the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/question_editor.png)

For the first field, type in the question: "Was this patient diagnosed with leukemia?" The next field is referred to as the *question frequency*. It indicates how many times this question is applicable to a patient. For example, if we were asking questions on what the date of birth was for this patient, we would select "once" since this question only makes sense to be asked once. However, if we were asking questions on whether this patient show symptoms of a headache. This can be asked multiple times throughout a patient's history. Although a person can be diagnosed with the same type of cancer multiple times throughout their life, for simplicity, we'll set the question frequency to once. Next, we can pick how the curator should answer this question. Multiple choice means that the curator must pick from a set of restricted choices. Free text means the curator may type the answer in a text box. Here, we choose **Multiple Choice**.

Next, we add what choices the curator should pick from. Let's add the choices **Yes**, **No**, and **Not Sure**.

Now, we pick keywords for this question. 

![alt tag](https://github.com/ICBI/medturk/blob/master/images/keywords.png)

Keywords are used to locate passages of text that might contain information relevant to answering this question. Here we add one keyword of **neuroblastoma**. Thus, any passage of text containing the keyword **neuroblastoma** will be presented to the curator. Note that if a patient's clinical notes do not contain the word **neuroblastoma**, a question will not be generated for that patient.


Finally, let's introduce the concept of a tag. Any question may contain tags. The tags are set in the questionnaire editor (not the question editor). After this, tags are available to be added in the question editor. The utility of a tag is apparent during downstream processing. The downloadable CSV file will contain a column for each tag. If 1 or 0 is entered if a question has that tag. Thus, to select all patients that have leukemia. You would query rows that contain a choice of 'Yes' and a leukemia tag value of '1'. Also, suppose we had asked more questions such as if this patient was diagnosed with ALL (acute lymphoblastic leukemia). We could associate two tags with this question: ALL and leukemia. Thus, in our downstream processing. We can select all patients that have a choice of 'Yes' and a leukemia tag of '1'. This selects patients with a cancer type of leukemia. For this tutorial I create two tags of neuroblastoma and leukemia. Your final questionnaire should look like the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/final_questionnaire.png)

We are now ready to create a data application.

## Step 4: Creating a Data Application
We want to apply our questionnaire to our clinical note set. We refer to this as an *application* or app for short. To create an app, click **Create New Application**.

![alt tag](https://github.com/ICBI/medturk/blob/master/images/application.png)

You need to also assign curators to this particular application.

Once the app is finished building. You will see the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/application_complete.png)

Here, the **Status** value of Active indicates the application is ready for use. The completion field reports how many questions requiring answering. In this case 0 of 100 questions have been answered. Let's start answering some questions!


## Step 5: Gathering Data
Let's take the role of a curator. Logout and login back in using the credentials of **curator@example.edu**. Once we log back in under this account, we will see something like the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/answer.png)

You may not see the same question. This is because medTurk randomly distributes questions. This helps prevent curators being assigned the same question.

Each square represents a passage of text that contained a keyword associated with the question. They are ordered by time. By hovering over each square, you can view that passage. This allows you to quickly scan back and forth through the patient's history to gain insight into answering this question. Since this question has a frequency of once, selecting an answer will automatically move you to the next question. Try answering a few yourself.

There's also another way to answer questions, and that's through the Bulk Answer page.

![alt tag](https://github.com/ICBI/medturk/blob/master/images/bulk_answer.png)

The bulk answer page has a lot more development needed. But the idea is that it may be possible to answer questions in bulk. 

## Downloading the Data
At any point, you may download the data by...

![alt tag](https://github.com/ICBI/medturk/blob/master/images/download_click.png) 

You'll receive a .csv file in your Downloads folder. Upon opening the file, you'll see something like the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/data.png)