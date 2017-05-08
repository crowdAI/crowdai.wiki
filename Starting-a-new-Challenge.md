### Step 1 : Organisation Participants

Define the Organization and Organization participants. 

Within the **crowdAI Webapp** the Organization and it's users are configured via a web page. These users are able to create and edit challenges, but cannot move the challenge into "starting soon" or "running" status. They may define all aspects of the grading architecture. 

### Step 2 : Challenge Configuration  

Within the **crowdAI Webapp** the following parameters required for grading are set:

- Challenge Identifier (slug)
- Python Class / Repo for challenge
- Grading Server (Redis) Host
- Answer file S3 URL 
- Grading Factor
- Threshold 
- Primary Score Fieldname 
- Optional Secondary Score Fieldname

In the example below, both challenges are graded on the same server at '128.179.153.194'

```
'remote_host' : '128.179.153.194',
    'remote_port' : 10087,
    'TIMEOUT_AUTHENTICATE' : 10,
    'challenges' : {
        'GeccoOptimizationChallenge2017': {
            "class": GeccoOptimizationChallenge2017,
            "TIMEOUT_EXECUTION" : 20,
            "secondary_score: false"
        },
        'OpenSNPChallenge': {
            "class": OpenSNPChallenge,
            "TIMEOUT_EXECUTION" : 20,
            "secondary_score: true",
            "answer_file" : 's3-us-east-1.amazonaws.com/crowdai/... answer.csv'
            "dataset_files" : 
                  [{"dataset_filename": "sample submission file", 
                    "url": 's3-us-east-1.amazonaws.com/crowdai/... sample.csv' },
                   {"dataset_filename": "image archive", 
                    "url": 's3-us-east-1.amazonaws.com/crowdai/... images.zip' }],
            "grading_factor": '0.5',
            "threshold" : 0.7
        }
```


### Grader

This determines which grading algorithm is applied to the challenge. It may also be manual in which case the grades and entered manually from the leaderboard view. 

### Answer File

For some challenges the submission will be compared to a known answer file. The grading algorithm will be chosen from a list. 

### Regrade Button

Pressing this button will re-run the grading for all received submissions.  This might be executed if the answer file was changed or the Grading Factor changed.
 

### Grading Factor

A grading factor less than 1.0 indicates that only a part of the submitted answer will be graded. This is for both grading performance reasons and to prevent participants from overfitting their submissions. 

At the end of the challenge the grading factor is manually set to 1.0, at which time all submissions will be re-graded using the Regrade button.

### Perpetual Challenge

If a challenge is marked ongoing, submissions can be made after the end of the challenge. In this case there is a leaderboard with two tabs, with one tab indicating post-challenge submissions.

### Primary and Secondary Scores

A challenge will have one scoring dimensions and optionally a second. This is configured using the scoring configuration fields:

- Primary Score Title
- Primary Score Order
- Secondary Score Title
- Secondary Score Order 


