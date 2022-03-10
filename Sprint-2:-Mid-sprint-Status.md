# Project Status Update:   Fixer
## Middle of Sprint 2
## Date:  3/10/2022
## Major Project Feature Summary:

**Major Project Feature**
See feature progress percentages:
* US00: Hosting Environment Setup - 100%
* US01: Sign-Up Page - 25%
* US02: Sign-In Page - 25%
* US03: Categorial Capabilities - 50%
* US04: Adding items - 50%
* US05: Update Items - 50%
* US06: Remove Items - 50%
* US16: AWS Infrastructure Connectivity - 50%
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

## Current Project Status:   _YELLOW_

So far this sprint we are still unable to close any of our implementation stories. We spent a large amount of time looking into integrating AWS Cognito with our user application and have decided that the learning curve for this integration is more than we have time for. We have pivoted to decide to create our own sign-in/up system using dynamoDB for storage. For this reason we are statusing yellow as we had to restart the sing-in/up stories. 

## Team Status Summary:

As stated in the previous section we need to redo our sign-in/up stories as we had to pivot away from using AWS's Cognito management service. Aside from these stories we were able to get our EC2 server running with scripts to test out our backend connections to the AWS DynamoDB tables we have for items and categories. We were successfully able to write and read from the DynamoDB and now to close these stories out will need to connect these backend functions with our FrontEnd.

## Team Goals for the upcoming week: 

The goal for this upcoming week is to implement our sign-in/up portion of the application from both a front end and a back end perspective. Additionally, if time permits, we plan to implement as many of our front end portions of the category and item table actions and connect our backend to those.

## Individual Team Member Status:

* **Kunal**: This week Kunal continued trying to integrate a backend script with the AWS Cognito service, he helped identify that the effort required to continue down this path was going to be more than anticipated or that we have time for.
    * **Next week:** This coming week Kunal will be working on implementing the python back end for our own sign-in/up methods storing user information in DynamoDB.
* **Margie**: This week Margie worked on trying out the backend python connection with the Category and Item tables in the DynamoDB on our EC2 server and using a test script was successfully able to test and see our database reacting to each of the items.
    * **Next week:** As front end UIs become available she will work on connecting the front end to our backend flask/python application. 
* **Tyler**:  This week Tyler was able to complete the set up of our EC2 server and verify that we were able to connect to our AWS database through the EC2 server.
    * **Next week:** Coming up he will focus on looking at our EC2 server environment and how we can properly capture it in GitHub.
* **Vandan**: This week Vandan worked on additional UI designs for our database. She also worked with Kunal to identify the need to switch our sign-in/up approach.
    * **Next week:** Previously Vandan had designed sign-in/up UIs and began implementation prior to us deciding to try Cognito. She will now work on using these designs and beginning implementation to create the custom sign-in/up UIs. Additionally, she will be working on implementation of our category and item accessors.

## Past week team activities:

* Sprint kickoff meeting 3/3/2022, Kunal, Margie, Tyler, Vandan
* Working group meeting 3/6/2022, Kunal, Margie, Tyler, Vandan
* WhatsApp daily communication, Kunal, Margie, Tyler, Vandan

## Team Project Decisions:

While we have spent a lot of time researching and trying to incorporate AWS's Cognito service for sign-up and sign-in management we have made the decision as a team to move away from using Cognito. As we are still towards the front end of our project we decided we needed to mke this decision now so we can move forward with a different solution. Our new plan will be to develop our own sign-in and sign-up system within our application using DyanmoDB to store our user log-in information.

## Other Comments:

No other comments