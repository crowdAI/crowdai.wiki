## Overview

crowdAI can use a custom OpenSim environment for grading.


## API Endpoints

Base url for all is https://crowdai.org/api

| Endpoint  | Verb  | Url Params  | Return  | Purpose  |
|---|---|---|---|---|
| /api_opensim_grading/:dev_api_key  | GET  | tbd           | | Verify Developer API key is valid  |  
| /api/opensim_gradings              | POST  | dev_api_key  | submission_id  | Create submission |
| /api/opensim_gradings/:dev_api_key  | PATCH | tbd         | | Upload GIF to submission  | 
