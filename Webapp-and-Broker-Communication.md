## Overview

The **crowdAI Broker** is the only component which communicates directly with the **crowdAI Webapp**. There are three API endpoints:

- Read Challenge Configuration
- Authenticate Participant
- Submit entry

## Authentication

An API key has been assigned to the Broker, and it is stored as an environment variable in the application.yml file of the **crowdAI Webapp** as **CROWDAI_API_KEY**. This key is passed with every API call in the header as authorization.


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



## Example API Calls


### Verify Developer API key is valid

**GET /api/external_graders/:dev_api_key**

```bash
curl -i -g -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -X GET "https://crowdai-stg.herokuapp.com/api/external_graders/[DEV_API_KEY]" -H 'Authorization: Token token="[ORGANIZER_API_KEY]"'
```

### Submit the grade

An integer submission ID is returned. This can be used to later PATCH the same submission, eg: to add media.

Required Fields

If submission graded successfully:

- challenge_client_name
- grading_status (graded)
- score
- score_secondary (optional)
- comment (optional)
- media_large (optional)
- media_thumbnail (optional)
- media_content_type (optional)


If grading failed:

- challenge_client_name
- grading_status  (failed)
- grading_message (grading error message)



**POST /api/external_graders**


```bash
curl -i -g -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -X POST "https://crowdai-stg.herokuapp.com/api/external_graders/[DEV_API_KEY]?challenge_client_name=bluebrainchallenge&grading_status=graded&score=0.99&media_large=[S3 Resource]&media_thumbnail=[S3 Resource]&media_content_type=image%2Fpng" -H 'Authorization: Token token="[ORGANIZER_API_KEY]"'
```

### Update existing submission

Any of the original submission fields can be updated, using a PATCH. The same body params as the POST.

**PATCH /api/external_graders**

