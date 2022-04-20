# Overview
This page will include our manual test cases to be performed as completion criteria for each of the user stories we will complete during this project. Each user story will have a set of test steps and we will record the current status against each of these test cases here.

# Automated Testing
> For automated testing we are going to be running our unit tests automatically upon check in to our development branch using Circular CI.
> Pylint will run on each code check-in to measure the quality of the source code being produced.

# Manual Testing
## Test Cases Sprint1
**US00: Hosting Environment Set-up**
> No test step here as this is not an application feature. Verify all tasks on the story are complete.

**US01: Sign-Up Page**
> Verify that the after successfully signing up into the application user has an account:
> 1. User enter the web application URL in the application.
> 3. User enter fill up all the fields of sign-up form.
> 3. User click on sign up button.
> 4. Verify the user now has an account.

**US02: Sign-In Page**
> Verify that the application help 
> 1. User enter the web application URL in the application.
> 2. User navigates to the web application homepage.
> 3. User enter the username and password in the sign-In form.
> 4. Verify that after successfully signing into the application user can view his/her items.

**US03: Categorial capability** 
> Verify that the application allows its user to add a category:
> 1. User enter the web application URL in the application.
> 2. User enter the username and password in the sign-In form.
> 3. User successfully logged into the application.
> 4. User can navigate to page to add a new category.
> 5. Verify that the User can enter a Category with a description and add it to their categories.

### Test Results Sprint 1
**US00: Hosting Environment Set-up**
> N/A

**US01: Sign-Up Page**
* Steps Pass: 1 - 3
* Steps Fail: 4 
  * Path to pass: Complete implementation of authentication via Flask built in auth

**US02: Sign-In Page**
* Steps Pass: 1 - 3
* Steps Fail: 4
  * Path to pass: Complete implementation of authentication via Flask built in auth

**US03: Categorial capability** 
* Steps Pass: 1, 2, 4, 5
* Steps Fail: 3
  * Path to pass: Complete implementation of authentication via Flask built in auth

## Test Cases Sprint 2

**US04: Add Item**
> Verify that the application allows its user to add an item:
> 1. User enter the web application URL in the application.
> 2. User enter the username and password in the sign-In form.
> 3. User successfully logged into the application.
> 4. User can navigate to page to add a new item.
> 5. Verify that the User can enter an item, to a category, with tags and it gets added to the database.

**US05: Update Item**
> Verify that the application allows its user to update an item:
> 1. User enter the web application URL in the application.
> 2. User enter the username and password in the sign-In form.
> 3. User successfully logged into the application.
> 4. User can navigate to page to update an existing item.
> 5. Verify that the User can get an item from its name.
> 6. Verify that the User can update the fields of the item and it reflects in the database.

**US06: Remove Item** 
> Verify that the application allows its user to update an item:
> 1. User enter the web application URL in the application.
> 2. User enter the username and password in the sign-In form.
> 3. User successfully logged into the application.
> 4. User can navigate to page to update an existing item.
> 5. Verify that the User can get an item from its name.
> 6. Verify that the User can delete the item and it reflects in the database.

### Test Results Sprint 2
**US04: Add Item**
* Steps Pass: 1, 2, 4, 5
* Steps Fail: 3
  * Path to pass: Complete implementation of authentication via Flask built in auth
![Add Item](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/add_item.png)

**US05: Update Item**
* Steps Pass: 1, 2
* Steps Fail: 3 - 6
  * Path to pass: Implementation of the UI to control updating item

**US06: Remove Item** 
* Steps Pass: 1, 2
* Steps Fail: 3 - 6
  * Path to pass: Implementation of the UI to control deleting item

## Test Cases Sprint 3
**US07: Search items**
> Verify that the application allows its user to search its items:
> 1. User enter the web application URL in the application.
> 2. User enter the username and password in the sign-In form.
> 3. User successfully logged into the application.
> 4. User can navigate to page to search an existing item.
> 5. Enter an items information.
> 6. Verify that the User can see the desired item.

**US19: Add Photo to Item**
> Verify that the application allows its user to add an item:
> 1. User enter the web application URL in the application.
> 2. User enter the username and password in the sign-In form.
> 3. User successfully logged into the application.
> 4. User can navigate to page to add a new item.
> 5. Verify that the User can enter an item, to a category, with tags and it gets added to the database.
> 6. Verify that the User can add upload a photo on the add item page.

### Test Results Sprint 3
**US07: Add Item**
* Steps Pass: 1, 2
* Steps Fail: 3 - 6
  * Path to pass: Complete front end implementaion of UI to search items.

**US05: Update Item**
* Steps Pass: 1, 2
* Steps Fail: 3 - 6
  * Path to pass: Implementation of the backend flask method to add photos to items.