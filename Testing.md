# Overview
This page will include our manual test cases to be performed as completion criteria for each of the user stories we will complete during this project. Each user story will have a set of test steps and we will record the current status against each of these test cases here.

# Automated Testing
> For automated testing we are going to be running our unit tests automatically upon check in to our development branch using Circular CI.
> Pylint will run on each code check-in to measure the quality of the source code being produced.
> * [CircleCI](https://app.circleci.com/pipelines/github/kunalsatija009/695-Stuff-tracker)

# Manual Testing
## Test Cases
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

**US07: Search items**
> Verify that the application allows its user to search its items:
> 1. User enter the web application URL in the application.
> 2. User enter the username and password in the sign-In form.
> 3. User successfully logged into the application.
> 4. Enter a search word in the search bar on the home page.
> 5. Verify that the User can see the matching item(s).

**US19: Add Photo to Item**
> Verify that the application allows its user to add an item:
> 1. User enter the web application URL in the application.
> 2. User enter the username and password in the sign-In form.
> 3. User successfully logged into the application.
> 4. User can navigate to page to add a new item.
> 5. Verify that the User can enter an item, to a category, with tags and it gets added to the database.
> 6. Verify that the User can add upload a photo on the add item page.

## Test Results
**US00: Hosting Environment Set-up**
* N/A

**US01: Sign-Up Page**
* Steps Pass: All
* Steps Fail: N/A
* Web Page:

![Sign Up](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/sign_up.png)

**US02: Sign-In Page**
* Steps Pass: All
* Steps Fail: N/A
* Web Page:

![Sign In](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/sign_in.png)
![Home Page](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/home_page.png)
![Home Page Display](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/homepage_2.png)

**US03: Categorial capability** 
* Steps Pass: All
* Steps Fail: N/A
* Web Page:

![Add Category](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/add_category.png)

**US04: Add Item**
* Steps Pass: All
* Steps Fail: N/A
* Web Page:

![Add Item](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/add_item.png)

**US05: Update Item**
* Steps Pass: All
* Steps Fail: N/A
* Web Page:

![Update Item](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/update_item.png)

**US06: Remove Item** 
* Steps Pass: All
* Steps Fail: N/A
* Web Page:

![Remove Item](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/remove_item.png)

**US07: Search items**
* Steps Pass: All
* Steps Fail: N/A
* Web Page(s):

![Search Bar](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/search.png)
![Search Display](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/search_tag.png)

**US19: Add Photo to Item**
* Steps Pass: All
* Steps Fail: N/A
* Web Page(s):

![All Items](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/all_items.png)
![Single Item](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/single_item.png)
![Related Items](https://github.com/kunalsatija009/695-Stuff-tracker/blob/main/images/related_items.png)