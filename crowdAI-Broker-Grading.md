## Overview

crowdAI can use a custom OpenSim environment for grading. The Challenge is marked as **external** in the challenge configuration.

## API Keys

Required with every submission:

- Host API Key (passed in the request header)
- Participant API Key (passed in the body)
- Challenge Client Name (a string uniquely identifying the challenge. Defined on the challenges page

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

Base url for all calls is ```https://crowdai.org/api```

| Endpoint  | Verb  | Url Params  | Return  | Purpose  |
|---|---|---|---|---|
| /api/external_graders/:dev_api_key  | GET  | :challenge_id           | | Verify Developer API key is valid  |  
| /api/external_graders              | POST  | :dev_api_key <br/> :challenge_id <br/> :grading_status <br/> :score  | :submission_id | Submit the grade |
| /api/external_graders/:dev_api_key  | PATCH | :submission_id  <br/> :s3_key       |  | Upload GIF to submission  | 


## Example API Calls


### Verify Developer API key is valid

**GET /api/external_graders/:dev_api_key**

```bash
curl -i -g -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -X GET "https://crowdai-stg.herokuapp.com/api/external_graders/[DEV_API_KEY]" -H 'Authorization: Token token="[ORGANIZER_API_KEY]"'
```

### Submit the grade

**POST /api/external_graders**


```bash
curl -i -g -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -X POST "https://crowdai-stg.herokuapp.com/api/external_graders/[DEV_API_KEY]?challenge_client_name=bluebrainchallenge&grading_status=graded&score=0.99&media_large=[S3 Resource]&media_thumbnail=[S3 Resource]&media_content_type=image%2Fpng" -H 'Authorization: Token token="[ORGANIZER_API_KEY]"'
```

### Update existing submission

Any of the original submission fields can be updated, using a PATCH. The same body params as the POST.

**PATCH /api/external_graders**

