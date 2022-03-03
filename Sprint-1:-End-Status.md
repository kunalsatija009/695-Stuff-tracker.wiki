# Project Status Update:   Fixer
## Sprint 1 End
## Date:  3/3/2022
## Major Project Feature Summary:

**Major Project Feature**
See feature progress percentages:
* US00: Hosting Environment Setup - 80%
* US01: Sign-Up Page - 70%
* US02: Sign-In Page - 70%
* US03: Categorial Capabilities - 50%
* US04: Adding items - 25%
* US05: Update Items - 25%
* US06: Remove Items - 25%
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

## Current Project Status:   _GREEN_ - _YELLOW_

While we were unable to completely close any of our Sprint 1 user stories much of Sprint 1 was spent setting up the different tools and environment that each of our other stories relied on. Now that that is mostly complete it will be easier to move forward on completion of each user story. Additionally, due to the unforeseen dependency issue we were able to pull in starting on the implementation of some of our Item database operations (Sprint 2 user stories). For these reasons we do not believe we are completely in a yellow status as long as we are able to move forward quicker now with our AWS tools being ready for use.

## Team Status Summary:

This sprint we were able to set up both our AWS Cognito user pool and DynamoDB tables for Items and Categories. The Cognito setup included setting up a UI for signing up and logging into our application. Remaining we need to have the sign-up/sign-in lead into the rest of our application. Without our EC2 server being ready for use we were unable to test our backend code for the Category database access, once we are able to test this and get the UI implemented we will be able to close out this story. Lastly, because we were unable to close our stories due to unforeseen dependencies we were able to get a start on implementing our accessor methods for the Items database which involved us pulling in and starting a few tasks from the Sprint 2.

## Team Goals for the upcoming week: 

The goal for this upcoming week is to complete our Sprint stories, finishing setting up our hosting environment, completing and testing the backend for sign-in and categories, and continue working on our Sprint 2 user stories.

## Individual Team Member Status:

* **Kunal**: Worked on backend python script to take the data from the Cognito log in and lead into the rest of our application.
    * **Next week:** Complete integration and testing of his script and working on implementing back end application for Sprint 2 user stories.
* **Margie**: Worked on backend python code to access and modify both our Category and Item databases. Working on setting up UTs. Having difficulty getting necessary environment setup for mocking the database in these tests.
    * **Next week:** Test the database classes and continue working on getting UTs set up. Additionally working on implementing back end application for Sprint 2 user stories.
* **Tyler**:  Created and set up our AWS account and set up access for the rest of the team members. Set up both our Cognito user pools and DynamoDB tables for Categories and Items.
    * **Next week:** Complete set up of our EC2 server for team testing to begin.
* **Vandan**: Worked on UI designs and customizing the user Log-in/Sign-up page for our application.
    * **Next week:** Design and implement the UIs for the Category and Item database methods.

## Past week team activities:

* Sprint midpoint meeting 2/24/2022, Kunal, Margie, Tyler, Vandan
* Working group meeting 2/24/2022, Margie, Tyler, Vandan
* WhatsApp daily communication, Kunal, Margie, Tyler, Vandan

## Team Project Decisions:
We are going to try using Flask to connect our FrontEnd with our BackEnd. A risk here is that our group has little experience with development that involves connecting a front end with a back end so this will be something that needs to be researched and learned by each team member. 

## Other Comments:
No other comments