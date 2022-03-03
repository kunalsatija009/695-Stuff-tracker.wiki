NOT UPDATED - 3/10/2022
# Project Status Update:   Fixer
## Middle of Sprint 2
## Date:  3/10/2022
## Major Project Feature Summary:

**Major Project Feature**
Sprint 1 includes the following features:
* US00: Hosting Environment Setup - 60%
* US01: Sign-Up Page - 40%
* US02: Sign-In Page - 40%
* US03: Categorial Capabilities - 25%
* US04: Adding items - 0%
* US05: Update Items - 0%
* US06: Remove Items - 0%
* US07: Search Items - 0%
* US08: Sell Items - 0%
* US09: Donate Items - 0%
* US10: Suggestions - 0%
* US11: Sorting Items - 0%
* US12: Share Option - 0%
* US13: warranty / guaranty / Expiration - 0%
* US14: Curency conversion - 0%
* US15: User-Guide - 0%
See [Fixer Project Board](https://github.com/kunalsatija009/695-Stuff-tracker/projects/1) for story/task progress.

## Current Project Status:   _GREEN_

We did not anticipate the dependency most of our tasks would have on the setup of our AWS environment so we were able to start creating outlines for our Python application but now that we have our AWS account setup we can begin to communicate with AWS via our application backend.

## Team Status Summary:
We are making good progress figuring out how to utilize the different services AWS has to offer. We are finding the research aspect takes more time than anticipated. We set up our GitHub code storage setup and started implementing our user stories in branches.

## Team Goals for the upcoming week: 

This upcoming week, now that we have our AWS account set up, we want to finish setup of the rest of our environment within AWS and begin communicating with it through our Python application. Mainly focused on finish up the log in capability and database communication.

## Individual Team Member Status:

* **Kunal**: Worked on becoming more familiar with AWS Cognito and researching how we can use it to integrate with our application for simple and effective user log in.
    * **Next week:** Complete integration with AWS Cognito with our backend application. 
* **Margie**: Worked on setting up the GitHub repo for code commits and started US03.03 which entailed setting up the outline for the code that would access our DynamoDB. Additionally began setting up classes to be used for Unit Testing.
    * **Next week:** Complete the connection code to our DynamoDB and hooking our unit tests up to Travis CI.
* **Tyler**:  Created and set up our AWS account and set up access for the rest of the team members. As well as researched and help plan the use AWS Cognito.
    * **Next week:** Complete setup of our AWS environment including the DynamoDB and the AWS Server.
* **Vandan**: Developed our test plan for this weeks stories and designed, created mock-ups, and began implementation of our user interfaces to support each user story.
    * **Next week:** Complete UI's for each user story.

## Past week team activities:

* Sprint kick-off meeting 2/17/2022, Kunal, Margie, Tyler, Vandan
* Working group meeting 2/20/2022 Kunal, Margie, Tyler
* Working group meeting 2/22/2022 Kunal, Tyler, Vandan

## Team Project Decisions:
We will be using AWS's Amazon Cognito which service that provides user authorization, authentication, and management of users for a web application. We can utilize the boto3 which is AWS's SDK for Python to interface with Cognito through our application. 

Additionally, for continuous integration we will be linking our unit tests up with Travis CI so that they run and status each time we commit new source code.

## Other Comments:
No other comments