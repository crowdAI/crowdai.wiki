## Grading

[[ OpenSim ]]  
[[ ffmpeg ]]   
[[ Grading Methods ]]   


## Strategy

To support the BBP challenge, openSNP and to harmonise the various grading mechanisms, a new unified grading architecture has been designed. crowdAI participants will download a Python client, develop their answer using this client and submit directly to crowdAI.

A submission client will be published on [PyPI](https://pypi.python.org/pypi) as a Python **pip** package. It will be possibly to include this directly into the challenge code, or it could also be a standalone step in a submission pipeline. Future versions will target other languages and frameworks.

This will be implemented as soon as possible against v1 of crowdAI, with the v2 designs being adjusted as necessary.

As part of the crowdAI open source philosophy, all of the grader code will be eventually open sourced and housed in this crowdAI Github organisation. 

## Goals

- Produce a unified grading architecture
- Be able to easily scale for specific challenges and point in time demand
- Reduce the per-challenge development effort, though it is expected there will always be some work required
- Optionally produce submission media for display on the leaderboard. This will include video, static images and audio.
- Allow the submission of code which would be executed on private servers, which would be required when challenge data cannot be released due to privacy reasons.
- Cater for a pluggable grading architecture, so that different resources could be applied at any time without a significant engineering effort.
- Capture submission code and publish on Github after the challenge has ended
- Reduce load on the Heroku web app by pre-processing media objects on the **crowdAI Broker**, and posting directly to S3.
- Monitoring of the infrastructure will be possible from a single dashboard within the **crowdAI Webapp**.
- Infrastructure configuration of a challenge will be specified from a single control panel within the **crowdAI Webapp**.
- Execution environment for the upcoming **crowdAI Dojo**.

## Existing processes

Each challenge has had their own grading method, and the configuration on the Challenge grading page has been changed for every challenge. Code on external servers has also been developed for the launch of each challenge. The new solution will address these issues.

At a high level there are two types of challenge:

- User submits a file which is compared against a known answer file on the Scipy Server (PlantVillage, Dark Skies, Ant Challenge)
- User executes their code in a client on their own machine to a grading server, which then posts the results of the attempt as well as media objects (video only to date) to crowdAI (Learning how to walk, BBP). The results are then displayed on the leaderboard. 

## Issues with the current architecture

Each challenge has required (usually last minute) changes to:

- External graders
- Back-end crowdAI code, eg: API endpoints
- Front-end code, especially the Leaderboard

Requirements of individual challenges are sometimes incompatible with previous challenges.

After a challenge has closed, crowdAI continues to accepts submissions for most challenges, so effectively all challenges are continuously running. The grading strategy needs to support all previous challenges as well as future challenges.

## Architecture Components 

See the **Architecture diagram**, below. The following components will make up the new crowdAI systems architecture. Some components may be easily replaced, and this will be noted.

This architecture could be replicated by other parties on private or public architectures, in line with the crowdAI open source approach. Eventually an install / developer guide will be written.

### crowdAI Webapp

The crowdAI front-end application is written in Ruby on Rails, and is hosted on Heroku (in the current repo). This component is currently being rebuilt with a new design, called "v2".

### Amazon S3 Storage

Amazon S3 is used to store files required for the application. Note that this could be replaced with a S3 compatible file store, such as [OpenStack Swift S3](https://github.com/openstack/swift3).

There is a single S3 bucket for crowdAI, which can be written to by either the **crowdAI Website** or the **crowdAI Broker**.

Types of objects stored:

- Web application media, such as participant profile images and uploaded images in challenge descriptions. This will be loaded to S3 and managed by the Ruby on Rails application, using the [Carrierwave](https://github.com/carrierwaveuploader/carrierwave) gem. 
- Submission visualizations and audio files. These will be generated on a **crowdAI Grader**, prepared in thumbnail and large size by the **crowdAI Broker** and published directly to S3. An API call is made to the **crowdAI Webapp** to  link these resources with a submission, and the webapp will then display them.
- Submission models. Selected large models generated for machine learning solutions, which could be reused by others. Further discussion is required here.

### crowdAI Broker

This is a queuing and coordination system between the other nodes. It will be a single server running on EC2 and be written in Python and using [socket.io](https://socket.io/) for client communication. Redis will be used to manage internal queues.

The broker will coordinate all work for crowdAI, and perform the following functions:

- Accept submissions from clients and send to the **crowdAI Grader** for grading.
- Post graded results to the **crowdAI Webapp** 
- Accept code to be executed, sanitize it, and then send to the **crowdAI Execution Server** for processing.
- Accept results from the **crowdAI Execution Server** and either submit to the grader or post directly to the **crowdAI Webapp**.
- Accept media generated by the **crowdAI Execution Server**, process for presentation on the web, submit to S3 and submit links to the **crowdAI Webapp**.
- Monitor processes on the  **crowdAI Grader** and **crowdAI Execution Server** and serve an API endpoint with process statuses for presentation on the **crowdAI Webapp** dashboard.
- Accept submitted code and post to Github to a private repo, with a user's permission at the per submission level. At the end of the challenge the repo will be made public.


### crowdAI Grading Server

https://github.com/spMohanty/GeccoOptimizationChallenge2017_job_factory

This is an optional server where a participant's code is executed. This could be to provide larger resources to the participants and thereby level the playing field, or could also be used to protect private data.

For the Stanford challenge, this was a modified OpenSim environment.

Source code for server builds will be added to Github, where appropriate.

The **crowdAI grading server** could be a fleet of servers. There will also be one instance with Redis running, where the work is accepted from the **crowdAI Broker**. This queue is then polled by the worker processes and the grading work completed.

Then the results it posted back to the Redis queue.

### crowdAI Client

To make submissions to all challenges, including completed challenges, the participant will download a Python package using **pip**. They will add their API Key and also a Challenge identifier (a string). 

The client can be used to submit an answer file directly, and will then function similarly to the older submission process. Files can also be submitted, but the preferred approach will be to submit solutions directly as Python data structures. To handle traffic, **socket.io** will be used for the exchange.

The client can also be included directly into prediction code. In this case the executing code will be optionally captured and submitted to Github.

### Github

For each challenge a new Github repo is created under the **crowdAI** organization. While the challenge is running, the repo will be private. A subrepo is created for each publishing participant, and then the incremental submissions will be commits. This way the development of the solution can be easily seen via Git diffs. 

Optionally the participant can fork the subrepo to their own Github account via a dialog within the **crowdAI Webapp** or directly from Github. 

Participants can indicate if they wish their submitted code to the published on Github. This can be indicated at the time of submission or anytime from the Leaderboard. 

All code is published under a **MIT licence**, and participants will be presented with a agreement dialog, either in the **crowdAI Client** or via a web page on the leaderboard. Details of agreements (time & date, IP) will be retained within the **crowdAI Webapp**.


## Implementation Activities

### Immediate

- Build the prototype servers, using the BBP as a model
- Modify API endpoints within the **crowdAI webapp** to accept data from the **crowdAI Broker** 
- Modify / hide the existing submission page within crowdAI
- Modify the Leaderboard to support the new media object strategy
- Develop the client and publish on PyPI.
- Support only running challenges (temporarily disable submissions for past challenges)


### After release of v2

- Github integration
- Redesign the challenge management page to handle the integration layer
- Design and build a management dashboard
- Develop grading and execution server build code using Chef or Fabric and publish on Github
- Support submissions for past challenges

[[ Archived documents ]]  