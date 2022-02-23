# Project Status Update:   Fixer
## Middle of Sprint 1
## Date:  2/23/2022
## Major Project Feature Summary:

**Major Project Feature % completed to date**
- Getting the time module 50%
- Time reporting dashboard 40%
- Prediction Module 15%
- Performance testing 0%
- Integration of authentication with platform 10%
- Full CI/CD implementation to AWS 60%
- Usability testing 0%

## Current Project Status:   _GREEN_

We did not anticipate the dependency most of our tasks would have on the setup of our AWS environment so we were able to start creating outlines for our Python application but now that we have our AWS account setup we can begin to communicate with AWS via our application backend.


## Team Status Summary:
We are making good progress figuring out how to utilize the 

## Team Goals for the upcoming week: 

This upcoming week, now that we have our AWS account set up, we want to finish setup of the rest of our environment within AWS and begin communicating with it through our Python application. Mainly focused on finish up the log in capability and database communication.


 
## Individual Team Member Status:
_For each team member, describe what work was done in the past week, how it contributed to which feature, any learnings this past week, and what is your planned activities for th uepcoming week_

* **Frank**: Worked on Building out the automated test pipeline, contributing to the CI/CD feature.  Becoming more familiar with some of the devops tooling. 
     **Next week:** compete the testing pipeline 


* **Chai**: Worked on setting up the performance testing tool framework, contributing to the performance testing feature.  Learned how to install this tool on a server in AWS.
     **Next week:** be able to run one full performance test



## Past week team activities:

Description of activities in past week and who was involved

* Working group meeting 2/14/2022 All, except Chai
* Pair programming on the reporting dashboard API 2/12, 2/13 Frank & Chai

## Team Project Decisions:
We will be using AWS's Amazon Cognito which service that provides user authorization, authentication, and management of users for a web application. We can utilize the boto3 which is AWS's SDK for Python to interface with Cognito through our application. 

## Other Comments:
No other comments