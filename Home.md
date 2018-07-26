# My App Name
[1-2 sentence description of the app]
This app is to measure patient care and satisfaction. It is a simple yes/no measure of contentment with healthcare facilities.
​
## Audience
[Who cares/uses it? why?]
Doctors and hospitals will use this app to collect data on patient care and their experience. Patients will use this app to record their experience.
​
## Experience
A user opens the app... [complete this thought]
...to provide feedback on patient care and is presented a single question with a simple yes/no answer button.
​
# Technical
## Models
[What data are we dealing with? What classes will we create for that data?]
No data, an email api to send the results.
results model for questions and answers

## Views
[What custom views do we need to create? Include pictures of your prototypes/sketches!]
I will need yes/no answer buttons and a single presented question. The last page will have a view allowing the patient to send the results to the email of choice.
UITableViewCell to present questions and answers
UIButtons for yes/no answers
UILabel for question
TextfieldView for typing in email
Send UI Button to send email

## Controllers
[What controllers will we need? What will they do?]
I will need a controller that will have only the question change after being answered by the patient. On the last page, the controller will need to include an api so that the patient can send the results. I will also need a login/sign up page controller.
QuestionViewController
SendViewController
​
## Other
[Any other frameworks / things we will need? Helpers? Services?]
I need an email api to be able to send the results from the user to the hospital.

# Weekly Milestone
Tasks (without timeline)-
Create an app where the patient is presented a single question at a time with 2 answers, yes and no. The last page needs to provide a way gather the results and send them to an email address. The UI should be simple and straightforward, one yes and one no answer. Wanted is a timer on each page of questions. It will help keep the patient moving through the questions and allow them to go with their gut feeling instead of debating answers. Answers cannot be changed or reviewed. It's loosely based on the Happy or Not Finnish company but aimed specifically at the med field. It is a simplistic design to measure patient wellness.

## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- task 1- create storyboard
- task 2- add questions
- task 3- add & connect buttons
- task 4- add function to rotate through questions
- task 5- add link to email so that email can be sent
- task 6- append answers to array to be called on by send function
- task 7- send email using api
- task 8- add timer
​- task 9- fix constraints and add dismiss function
- task 10- figure out how to not be able to edit results
- task 11- dismiss keyboard

## Week 5 - Finish Features - will be gone mon-wed
[List of tasks to complete the implementation of features]
- task 1- finish week 4 tasks for thurs/fri
- task 2
- task 3
- [...]
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- task 1- test
- task 2- debug
- task 3- fix UI
- task 4- try shipping