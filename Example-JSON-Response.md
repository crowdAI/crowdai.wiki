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