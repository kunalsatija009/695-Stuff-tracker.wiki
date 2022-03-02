# Overview
The Fixer application is aimed at any person who has items in their lives they want to have an easy way to manage and track. A user will be able to create a profile and add items to their inventory. For each item a user will be able to add tags to quicker search capability as well a photo of the item. Users will then categorize their items in a way that is easy for them to track. In addition we plan to add capabilities to search for an item in your database via photo recognition, share items with friends, and create links to Facebook Marketplace where they can sell items.

Fixer will be a web application hosted on AWS S3 with the python backend application being hosted in Lambda. The backend application will be responsible for querying the database of user items and inventory to add, remove, and search for items. The backend will also be responsible for communicating with the photo recognition software and Facebook Marketplace.

# Technology Stack
## Languages
* Back End: Python with Flask
* Front End: HTML/CSS, Bootstrap

## Tools
* DynamoDB: Database
* Sign-up management: Cognito
* AWS SDK library for Python: Boto3
## Infrastructure
* Hosting Platform: Free Tier AWS (S3, Lambda)
   * AWS Services that we plan to use
   * S3: Store files (pictures), Website hosting
   * Lambda: Host the code

# Solution Design
The Fixer software will communicate with the user who will input and search for their items, the Facebook Market place to link any items for sale to their respective entry in Fixer, and TinSearch which will be used to search photos via photo recognition. Within fixer we will have our front end web page that allows the use to make requests and provide input to Fixer, the backend python application which will be in charge of performing all the functionality and capabilities of the application, and our database which will be queried by the python application and hold the users account information, item inventory, and photos.
## High-Level Context View
![Context Diagram](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/Context%20Diagram.png)
## Container View
![Container Diagram](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/Container%20Diagram-1.png)

# Non-functional Requirements
* Performance:
  *   The system shall respond to each user search inquiry within 5 seconds of sending the search.
* Security:
  *   The system shall only allow users to access another user’s database information that they tag as public.
* Scalability:
  *   The system shall allow for up to 10,000 active users at a time.
* Reliability:
  *   The system shall experience less than 1 critical failure per one month time frame.
* Testability:
  *   The system shall pass all unit tests.
  *   If a unit test fails the failure shall be resolved within 1 business day.

# Assumptions
* Using all the AWS services  previously mentioned will be in the free tier.
* We will be able to integrate our software with the TinSearch photo recognition software. 
