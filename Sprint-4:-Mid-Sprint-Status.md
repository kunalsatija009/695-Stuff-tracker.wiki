# Project Status Update:   Fixer
## Middle of Sprint 4
## Date:  4/14/2022
## Major Project Feature Summary:

**Major Project Feature**
See feature progress percentages. Note these are subject to change based on our decision between AWS and Firebase:
* US00: Hosting Environment Setup - 100%
* US01: Sign-Up Page - 100%
* US02: Sign-In Page - 100%
* US03: Categorial Capabilities - 100%
* US04: Adding items - 100%
* US05: Update Items - 100%
* US06: Remove Items - 100%
* US07: Search Items - 75%
* US16: AWS Infrastructure Connectivity - 100%
* US17: Automatic Deployments from GIT to EC2 Server - 100%
* US18: Automatic Deployment on EC2 server - 75%
* US19: Add Photo to Item - 25%
* US20: Defect Processing - 0%
   * Known Defect:
      * Sign-out capability
      * Color scheme on webpage

Future Enhancement Development: 
* US08: Sell Items
* US09: Donate Items
* US10: Suggestions
* US11: Sorting Items
* US12: Share Option
* US13: warranty / guaranty / Expiration
* US14: Currency conversion
* US15: User-Guide

See [Fixer Project Board](https://github.com/kunalsatija009/695-Stuff-tracker/projects/1) for story/task progress.

## Current Project Status:   _GREEN_

Out current sprint status is green. We are on track to complete our final features and have made good strides on some of our GitHub actions and automatic deployment.

## Team Status Summary:

Currently our team is in good standing to finishing the remaining features which are the search and add photo features. As well as improve upon our current CI/CD pipeline. Right now we are running pylint and circularCI (running our UTs) upon code check in. There is an error code reported at the end of running the pylint script that needs to be looked into but we do get a score reported currently. Additionally, we currently are getting a certificate error when getting to the main portion of our app that can be bypassed in some browsers but ultimately we need to get the certificate working so that anyone can run the app from any browser. 
 
## Team Goals for the upcoming week: 

The goal for this upcoming week is to complete implementation of the search function, complete implementation of adding a photo to S3 and storing a link in DynamoDB for a specific item as well as begin or complete display of the photo. We will also aim to fix our background color issue. Lastly, we will continue to improve our use of GitHub actions in our CI/CD pipeline and properly authenticate our application using a certificate.

## Individual Team Member Status:

* **Kunal**: This week Kunal did research and began looking into adding photos for items to our S3 bucket so that we can use those photos to display along side other item info for each item.
    * **Next week:** This coming week Kunal will be continuing to implement and integrate our photo adding/displaying capability to our application.
* **Margie**: This week Margie completed worked on integrating the search capability, which is still currently in progress. She also set up our circularCI config to run our current set of unit tests. Additionally Margie has been continually working to maintain the Wiki and Project in GitHub.
    * **Next week:** This coming week Margie will continue to look into fixing the pylint yml file so that it does not report an error, adding additional unit tests, and also looking at integrating a code coverage report. Additionally she will be completing the development and integration of our search capability from front end to back end. 
* **Tyler**:  This week Tyler set up our S3 service for storing item photographs that users upload. Additionally Tyler continues to work on getting our application to automatically run upon deployment to our server and working on getting a working certificate for our application as we are using https.
    * **Next week:** Coming up Tyler will be continuing to work on getting a certificate in place for proper access to our application.
* **Vandan**: This week Vandan worked on implementation of our search item page.
    * **Next week:** Coming up Vandan will be focused on fixing the issues seen with our CSS/JS relating to the color issue of the background of our application.

## Past week team activities:

* Sprint kickoff meeting 4/7/2022, Kunal, Margie, Tyler, Vandan
* Working group meeting 4/11/2022, Kunal, Margie, Tyler, Vandan
* Working meeting 4/12/2022, Margie, Vandan
* Working meeting 4/13/2022, Margie, Tyler
* WhatsApp daily communication, Kunal, Margie, Tyler, Vandan

## Team Project Decisions:

No major project decisions this week.

## Other Comments:

No other comments