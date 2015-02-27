In this tutorial, we use simulated data to investigate cancer diagnoses for 100 children. We are interested if children were diagnosed with leukemia or neuroblastoma.

## Step 1: Adding Curators
To add a curator, click **Add Curator** in the Admin Page. You'll see the following:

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

For the first field, type in the question: "Was this patient diagnosed with leukemia?" The next field is referred to as the *question frequency*. It sets how many times this question can be answered for a patient. For example, if we are asking a question such as *When was this patient born?*, we'd choose **once** since this question only makes sense to be answered once. However, if the question is *When did this patient receive radiation therapy?*, this can be answered multiple times. For this tutorial, we'll set the question frequency to **once**. Next, we select how the curator should answer this question. **Multiple Choice** means the curator must pick from a finite set of choices. Free text means the curator may enter any answer. Here, we choose **Multiple Choice**. Let's add the choices of **Yes**, **No**, and **Not Sure**. Now, we pick keywords for this question. 

![alt tag](https://github.com/ICBI/medturk/blob/master/images/keywords.png)

Keywords are used to locate passages of text that may be relevant to answering the question. Let's add a keyword of **neuroblastoma**. Thus, any passage of text containing the keyword **neuroblastoma** will be presented to the curator. If a patient's clinical notes do not contain the word **neuroblastoma**, the question will not be asked for that patient.

Finally, let's introduce the concept of a tag. The utility of a tag is apparent during downstream processing. The downloadable CSV file will contain a column for each tag which will contain a value of either a **1** or a **0**. If a question is tagged with "leukemia" then, during analysis, to select all patients diagnosed with leukemia, select rows with choice =**Yes** leukemia=**1**. This allows questions to be tagged according to broader categories (e.g., ALL is a type of leukemia). For this tutorial, let's create two tags of **neuroblastoma** and **leukemia** (this is done in the last section of the questionnaire editor). Aftwards, edit each question by adding the appropriate tag to each. Your final questionnaire should look like the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/final_questionnaire.png)

We are now ready to create a data application.

## Step 4: Creating a Data Application
We want to apply our questionnaire to our clinical note set. We refer to this as an *application* or app for short. To create an app, click **Create New Application**.

![alt tag](https://github.com/ICBI/medturk/blob/master/images/application.png)

Give this application a name and description. Also, choose the questionnaire we just created. Also, assign a curator (the one we created earlier) to this application. If a curator is not assigned, they will be unable to answer questions for this application. Click **Build**. Once the app is finished building. You will see the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/application_complete.png)

Here, the **Status** value of Active indicates the application is ready for use. The completion field reports how many questions requiring answering. In this case 0 of 100 questions have been answered. Let's start answering some questions!


## Step 5: Gathering Data
Let's take the role of a curator. Logout and login back in using the credentials of **curator@example.edu**. Once we log back in under this account, we will see something like the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/answer.png)

You may not see the same question. This is because medTurk randomly distributes questions. This helps prevent curators being assigned the same question.

Each square represents a passage of text that contained a keyword associated with the question. They are ordered by time. By hovering over each square, that passage with the keyword will appear. This allows a curator to quickly scan back and forth through the patient's history to gain insight into answering this question. Since this question has a frequency of once, choosing an answer will automatically move you to the next question. Try answering a few.

There's also another way to answer questions: through the **Bulk Answer** page. Click on the **Bulk Answer** link on the left menu. You will see something like the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/bulk_answer.png)

The idea of the **Bulk Answer** page, is it may be possible to answer questions in bulk. As an example, suppose a common phrase such as "patient has complained of severe headaches" is shared across many patients. If the question is "Did this patient complain of severe headaches? We may answer yes. Supposing 50 patients shared this phrase, we will now have structured data for 50 patients. This accelerates the completion of the application. You may also choose **Not Relevant**. For example, suppose you are asking whether this patient is caucasian. If the keywords are "white" or "caucasian", phrases such as "white blood cell" or "Dr. White prescribed.." will be present. By ignoring these, we can possibly reduce the number of questions curators need to answer.

## Downloading the Data
At any point, you may download the data by clicking the **Download** link for a given application.

![alt tag](https://github.com/ICBI/medturk/blob/master/images/download_click.png) 

You'll receive a .csv file in your Downloads folder. Upon opening the file, you'll see something like the following:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/data.png)