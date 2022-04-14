# Project Status Update:   Fixer THIS IS FUTURE STATUS CHECK BACK ON 
## End of Sprint 4
## Date:  4/21/2022
## Major Project Feature Summary:

**Major Project Feature**
See feature progress percentages. Note these are subject to change based on our decision between AWS and Firebase:
* US00: Hosting Environment Setup - 100%
* US01: Sign-Up Page - 75%
* US02: Sign-In Page - 75%
* US03: Categorial Capabilities - 100%
* US04: Adding items - 100%
* US05: Update Items - 100%
* US06: Remove Items - 100%
* US07: Search Items - 50%
* US11: Sorting Items - 0%
* US16: AWS Infrastructure Connectivity - 100%
* US17: Automatic Deployments from GIT to EC2 Server - 100%
* US18: Automatic Deployment on EC2 server - 50%
* US19: Add Photo to Item - 25%
* US20: Defect Processing - 0%

Future Enhancement Development: 
* US08: Sell Items
* US09: Donate Items
* US10: Suggestions
* US12: Share Option
* US13: warranty / guaranty / Expiration
* US14: Currency conversion
* US15: User-Guide

See [Fixer Project Board](https://github.com/kunalsatija009/695-Stuff-tracker/projects/1) for story/task progress.

## Current Project Status:   _YELLOW_

This sprint we ultimately decided to move forward with using Cognito for our sign-in/sign-up management. We have some implementation to work through but are very close to completing this. Additionally we have completed user stories to perform the basic CRUD operations on our items and moving forward will be implementing adding photos to items and searching for items.

## Team Status Summary:

As stated in the previous section this sprint we decided to move forward with Cognito. Upon further investigation we were able to retrieve a one time code from cognito after a user sign's in which we can use through a series of requests to acquire the users username. We are working through completion of this implementation and it is slated to complete within the week. We also added a few more front end/backend pages for viewing a users items, updating the items, and removing the items along with the backend python/flask methods to achieve these operations. Lastly, we have integrated a couple actions into our code to run on each check in. We are using pylint to review our code quality, and CircleCI to run our unit tests automatically. We are still in the works of getting these up and running properly but have the yaml files in place and currently running.
 
## Team Goals for the upcoming week: 

The goal for this upcoming week is to complete implementation of signin/signup now that we have a clear defined path forward. We will be looking at cleaning up our CI environment and getting a certificate in place as our application uses https. Additionally, we plan to begin our sprint 4 implementation of the search feature as well as adding photos to items. 

## Individual Team Member Status:

* **Kunal**: This week Kunal did research and some initial implementation looking at how to acquire the users username from cognito when a user signs in. Additionally, Kunal set up our connection with CircularCI to automate our unit testing while writing additional unit tests.
    * **Next week:** This coming week Kunal will be wrapping up implementation of connecting our application with cognito and providing it a username.
* **Margie**: This week Margie completed the backend database methods for the search capability of items and wrote some unit tests for the database access methods and integrated the new UIs with our backend flask application. Additionally, Margie helped looking into getting a username from the cognito return and set up our pylint action. 
    * **Next week:** This coming week Margie will fix our pylint action (it is currently faulting after reporting a score), work on the back end for adding a photo, and integrating any new UIs with the backend application.
Pylint
* **Tyler**:  This week Tyler helped to research and develop a script to take the code returned from Cognito to request access to the username of the logged-in user. Additionally, Tyler worked to get our URLs set up.
    * **Next week:** Coming up Tyler will be working to get a certificate in place for proper access to our application. Also Tyler will be looking into additional CI actions to help automate our testing and deployment further.
* **Vandan**: This week Vandan worked on implementation of our remove, update, and display items pages.
    * **Next week:** Coming up Vandan will be working on our search item page and then helping to integrate with the backend.

## Past week team activities:

* Sprint kickoff meeting 3/31/2022, Kunal, Margie, Tyler, Vandan
* Working group meeting 4/4/2022, Kunal, Margie, Tyler, Vandan
* Working group meeting 4/6/2022, Kunal, Margie, Tyler, Vandan
* WhatsApp daily communication, Kunal, Margie, Tyler, Vandan

## Team Project Decisions:

Of note this week we made large strides to better understand Cognito and have decided to push forward with using this for our user sign-in/sign-up authentication and management. Also, as we come down to the end of the project we organized our project backlog to move some features to our list of potential future enhancements to focus on delivering a the most value to our project in the time we have left while leaving time for bug defect processing.

## Other Comments:

No other comments