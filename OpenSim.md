## Overview

crowdAI can use a custom OpenSim environment for grading. The Challenge is marked as OpenSim grading in the challenge configuration, and the grader is configured according to [[ OpenSim Grading Configuration ]].

## API Keys

There are two API keys required with every submission.

#### Organizer API Key

The Organizer may find their API key on their organizer page, and may request the key be recycled. If the key si recycled the old key is immediately invalidated.

The Organizer API key is passed over https with API call in the header.

```bash
-H 'Authorization: Token token="[ORGANIZER_API_KEY]"'
```

#### Developer API Key

The developers may find their API keys on their profile page, and may also recycle them at any time. As with the organizer, the old keys are immediately invalidated when recycled. The Developer API keys are passed as request parameters.


## API Endpoints

Base url for all is https://crowdai.org/api

| Endpoint  | Verb  | Url Params  | Return  | Purpose  |
|---|---|---|---|---|
| /api_opensim_grading/:dev_api_key  | GET  | tbd           | | Verify Developer API key is valid  |  
| /api/opensim_gradings              | POST  | dev_api_key  | submission_id  | Create submission |
| /api/opensim_gradings/:dev_api_key  | PATCH | tbd         | | Upload GIF to submission  | 


## Example API Calls


### Verify Developer API key is valid

**GET /api_opensim_grading/:dev_api_key**

curl -i -g -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -X GET "https://www.crowdai.org/api_opensim_grading/[DEV_API_KEY]" -H 'Authorization: Token token="[ORGANIZER_API_KEY]"'


### Submit the grade

curl -i -g -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -X PUT "http://localhost:3000/api/external_graders/a1f15d785c7e0ed1aaa0504df408399d?challenge_id=4&grading_status=graded&score=0.99" -H 'Authorization: Token token="[ORGANIZER_API_KEY]"'