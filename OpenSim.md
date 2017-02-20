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

Base url for all calls is ```https://crowdai.org/api```

| Endpoint  | Verb  | Url Params  | Return  | Purpose  |
|---|---|---|---|---|
| /api_opensim_grading/:dev_api_key  | GET  | :challenge_id           | | Verify Developer API key is valid  |  
| /api/opensim_gradings              | POST  | :dev_api_key <br/> :challenge_id <br/> :grading_status <br/> :score  | :submission_id | Submit the grade |
| /api/opensim_gradings/:dev_api_key  | PATCH | :submission_id  <br/> :s3_key       |  | Upload GIF to submission  | 


## Example API Calls


### Verify Developer API key is valid

**GET /api_opensim_grading/:dev_api_key**

```bash
curl -i -g -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -X GET "https://www.crowdai.org/api/opensim_gradings/[DEV_API_KEY]" -H 'Authorization: Token token="[ORGANIZER_API_KEY]"'
```

### Submit the grade

**POST /api/opensim_gradings**


```bash
curl -i -g -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -X POST "https://www.crowdai.org/api_opensim_gradings/[DEV_API_KEY]?challenge_id=4&grading_status=graded&score=0.99" -H 'Authorization: Token token="[ORGANIZER_API_KEY]"'
```

### Upload GIF to submission

**PATCH /api/opensim_gradings/:dev_api_key**

```bash
curl -i -g -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -X PATCH "https://www.crowdai.org/api_opensim_gradings/[DEV_API_KEY]?submission_id=1234&s3_key=[S3_KEY]" -H 'Authorization: Token token="[ORGANIZER_API_KEY]"'
```

**Example Call**

```bash
HTTP/1.1 200 OK
X-Frame-Options: SAMEORIGIN
X-XSS-Protection: 1; mode=block
X-Content-Type-Options: nosniff
Content-Type: application/json; charset=utf-8
ETag: W/"26fc5d3b6df34dc90bc2a921b6ca840f"
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 75b9ab67-e21b-425b-b19a-9190eef23449
X-Runtime: 2.162171
Transfer-Encoding: chunked

{"message":"Animated GIF accepted for processing."}%
```

## API Error Return codes

If the key cannot be found

```bash
HTTP/1.1 400 Bad Request
X-Frame-Options: SAMEORIGIN
X-XSS-Protection: 1; mode=block
X-Content-Type-Options: nosniff
Content-Type: application/json; charset=utf-8
Cache-Control: no-cache
X-Request-Id: 14343ec9-9483-4618-9c06-b65cf594da9a
X-Runtime: 0.324404
Transfer-Encoding: chunked

{"message":"The specified key does not exist."}
```