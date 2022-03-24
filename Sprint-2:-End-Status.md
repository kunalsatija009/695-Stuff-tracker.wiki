# Project Status Update:   Fixer
## Sprint 2 End
## Date:  3/24/2022
## Major Project Feature Summary:

**Major Project Feature**
See feature progress percentages:
* US00: Hosting Environment Setup - 100%
* US01: Sign-Up Page - 60%
* US02: Sign-In Page - 60%
* US03: Categorial Capabilities - 100%
* US04: Adding items - 100%
* US05: Update Items - 50%
* US06: Remove Items - 50%
* US07: Search Items - 0%
* US08: Sell Items - 0%
* US09: Donate Items - 0%
* US10: Suggestions - 0%
* US11: Sorting Items - 0%
* US12: Share Option - 0%
* US13: warranty / guaranty / Expiration - 0%
* US14: Curency conversion - 0%
* US15: User-Guide - 0%
* US16: AWS Infrastructure Connectivity - 100%
* US17: Automatic Deployments from GIT to EC2 Server - 100%
* US18: Automatic Deployment on EC2 server - 50%
* US19: Add Photo to Item - 0%

See [Fixer Project Board](https://github.com/kunalsatija009/695-Stuff-tracker/projects/1) for story/task progress.

## Current Project Status:   _YELLOW_

Currently we have our application deployable at http://app.stevensfixerapp.com:5000/. We are still working through a story to automatically run and deploy our website each time we check into the main branch so we will not have to manually run it. The reason we are at status yellow is we still have a few items from sprint 1 and 2 incomplete. 

## Team Status Summary:
Currently we have our application deployable at http://app.stevensfixerapp.com:5000/. We have 5 front end pages implemented: sign-in, sign-up, home page, create category, and add item. We are still working through fully implementing our login and sign-up capabilities with proper user authentication. Additionally to wrap up sprint 2 milestone we just need to implement the front end pages for updating and deleting an item. It was a group effort by all of us to get all the pieces of our environment, front end, and backend working together to get our app up and running.

## Team Goals for the upcoming week: 

This up coming week our goal is to get the login and sign-up capabilities fully implemented with proper user authentication. Pages created for updating and deleting items are also things we want to get wrapped up so we can close out sprint 2 items. Additionally we will get started implementing search items, sort items, and adding a photo to an item. From our devops perspective we will be working on the automatic running on our website upon each new deployment to the main branch.

## Individual Team Member Status:

* **Kunal**: Kunal worked on setting up our flask application to communicate with the front end HTML and implemented the flask methods for sign-in and sign-up. Worked on integrating all components together for the demo.
    * **Next week:** Complete implementation of sign-in and sign-up on the backend using the flask login authentication module.
* **Margie**: Worked on finishing up the category and item connections to our DynamoDB and implemented the flask methods for create item and create category. Worked on integrating all components together for the demo.
    * **Next week:** Create sprint 3 test cases, hooking our unit tests up to Travis CI, and beginning to implement our item search backend.
* **Tyler**:  Set up our github with automatic deployment so that each time we commit to our main branch the code is automatically pulled onto the EC2 server. Worked on integrating all components together for the demo.
    * **Next week:** Complete setup to automatically run our application when new code gets deployed on the EC2 server.
* **Vandan**: Completed development of HTML pages for sign-in, sign-up, home page, create category, and create item. Worked on integrating all components together for the demo.
    * **Next week:** Designing and developing front end for the remove item and update item pages.

## Past week team activities:

* Sprint midpoint meeting 3/13/2022, Kunal, Margie, Tyler, Vandan
* Sprint midpoint meeting 3/19/2022, Kunal, Margie, Tyler, Vandan
* Demo prep meeting 3/21/2022, Kunal, Margie, Tyler, Vandan
* Final Demo Prep meeting 3/23/2022, Kunal, Margie, Tyler, Vandan
* WhatsApp daily communication, Kunal, Margie, Tyler, Vandan

## Team Project Decisions:
We decided for our user authentication we will be moving forward with trying to implement the authentication using flask's login module.

## Other Comments:
No other comments