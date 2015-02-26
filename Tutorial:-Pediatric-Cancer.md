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
We need to upload the clinical note set for these 100 children (this simulated dataset is made available with medTurk). In the Admin page, click **Add Clinical Note Set**. Enter a name You may enter an optional description and a required name. Select *pediatric_cancer* from the Source dropdown. See screenshot below:

![alt tag](https://github.com/ICBI/medturk/blob/master/images/create_curator.png)

medTurk looks for folders in the *datasets* directory. To add your own clinical note sets, create a new folder under *datasets* and add your clinical note files there (see: Uploading a Clinical Note Set for more details).

This makes the dataset available for data application.

## Step 2: Creating a Questionnaire
With the clinical note set uploaded, we now need to specify what questions should operate on these data. To do this, click **Create New Questionnaire**. You will see a menu as shown below:

[TODO: Insert screenshot]


## Step 3: Creating a Data Applications
Now we want to *apply* our questionnaire on our dataset to create a Data Application. To do this...

You need to also assign curators to this particular application.

## Step 4: Gathering Data
Now that the application is underway, have the curators login. They will be presented with questions to answer.


## Downloading the Data
At any point, you may download the data by... 