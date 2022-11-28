Welcome to the GROUP13-MEAL-PLANNING-PROJECT wiki!

**Lab on Sep 29:**
- All members attended the meeting.
- Our TA explained the setup of the weekly lab discussions.
- The TA will discuss with the group on how to do Project Part 2 in the next lab.

**Lab on Oct 6:**
- All members attended the meeting.
- Our TA explained what should be done by next week.

How we divided up the work for Project Part 2:
1. Project backlog: 
* Shiv (Ingredients Storage and Shopping List)
* Samir (Meal Plan and Recipes)

2. User interface mockups and storyboard sequences:
* Ishaan (Ingredients Storage)
* Shiv (Recipes)
* Neville (Shopping List)

3. Object-Oriented Analysis:
* Logan
* Scott


**Lab on Oct 13:**
1) Review the Project Backlog for October 14 deliverable 
2) Review CRC cards for October 14 deliverable 
3) Review UI implementation for October 14 deliverable 
4) Clarify additional questions

_Questions & Feedback_

Project backlog:

UI implementation :
Are we looking at the unit as kg or as a number? For physical items like vegetables and fruits, it's easy to work with whole numbers, but condiments will require kgs and so on. What do we consider amounts? $ or quantity?

Ingredients:
How should we comment on our UI implementation?
US 01.06.01 - under the sorting for the field, how do we sort by description?
US 01.01.01 is the unit field a count category (number of items), or is the weight category (pounds, kg, grams) similarly, is the amount field a count category ($), or is it a weight category?
In our implementation of ingredients, we have made it so that a user can’t add a new ingredient if they haven't completed four required fields (name, description, category and image) - is this approach correct? As per US 04.05.01, a user does not have to complete all the fields when adding a new ingredient. 

Recipes:

Shopping list:

Meal plan:

CRC Cards:
Feedback provided from TA - Must be more descriptive attributes and methods must be able to be derived from the responsibilities section of the CRC cards


In Attendance: 
* Scott
* Samir
* Neville
* Shiv 

Not in Attendance: 
* Logan - Chem Midterm,
* Ishaan - Personal emergency


**Lab on Oct 20:**
1) Get TA feedback on recent progress for project part 3 deliverable
2) Get feedback on UML, CRC and UI mockup
3) Discuss the implementation process for recipe and ingredients items including insight on Android three-tier implementation (Data layer, Domain Layer and UI Layer)


TA recommendation :

Ingredient:

Ingredient storage should be done through a linked list in firebase 

Recipes :

Implement recipe storage using a linked list storage

**Lab on Oct 27:**
1) Get feedback on Ingredient storage and address issues with Linked List implement
2) Get feedback on Firebase storage 

TA recommendation:

Ingredient and recipe storage:

Firebase should be used as the goto mechanism for storing, adding, deleting and editing rather than a Link List


**Lab on Nov 3:**
1) Last-minute feedback on project part 3 submission
2) Get feedback on UML 
3) Address questions related to Login and Register functions

TA recommendation:

UML:

Need more clarity on the diagram, make sure all methods function and classes in code match exactly with the UML

Ingredient and Register:

Use collections in Firebase to store nested items for ingredients and recipes


**Lab on Nov 17:**
1) Demo for project part 3 (halfway checkpoint)
2) Feedback on work done so far Meal Plan items and tidy up of Ingredient and Meal plan activities
3) Get recommendations on a unique feature

TA feedback:

Demo:

- Need to be more concise and fluid, only one person should be presenting and the transition between the activities should make sense and must have an explanation of what the intended outcome was
- Need to prepare a final presentation (needs to be close to 10 mins)

Meal Plan and Ingredient UI :
- UI changes including styling changes and layout suggestions


Unique feature:
- Must have something that other groups do not (login and forget password does not count as unique feature)



**Lab on Nov 24:**
1) Get feedback on fixes from the project part3 deliverable
2) Get feedback on UI for the app
3) Get insight into Unique functionality

TA feedback:

Feedback on Project part 3:

- Need to change UI mockup and user stories - must fit on a page, provide a link to the Figma page 
- Need to fix up UML (improper multiplicity and need to ensure the interface is used right)


UI for an app:

- There should be more colours (change button colour or app background)
- Stylistic changes (location of buttons - add, sort, logout)

Unique functionality:
- Implement a share functionality for users to share their recipe 
- Users can share recipes by clicking the share button 
