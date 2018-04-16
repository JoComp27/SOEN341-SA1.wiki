Meeting Recap Week 1 recap :

GitHub Introduction / Setting everything
Introduction to possible IDE and other Dev Environment Tools for the project
Introduction to Project template : https://code.tutsplus.com/tutorials/how-to-create-a-phpmysql-powered-forum-from-scratch--net-10188
Introduction to project idea : https://www.youtube.com/watch?v=d7OoKJur84o&ab_channel=zapingosays Code Envato Tuts+ How to Create a PHP/MySQL Powered Forum From Scratch In this tutorial, we're going to build a PHP/MySQL powered forum from scratch. This tutorial is perfect for getting used to basic PHP and database usage. If you need extra help with this or any... YouTubezapingosays How to Use Yik Yak App


***********************
Meeting Date: Jan-25-2018
Time: 9 am to 10.30 am
Location: Webster Library

Decided on a name 'Okapi' for our project

Analyzed the backend sql queries which will be used to create tables to store data

The following webpages will be created in sprint 2:

1. Welcome page, this lists the following features:
  - Top 10 questions based on ranking: Clicking on any question, opens the page for that question and its sorted answers
  - A search box for finding questions
  - A login and registration option
  - A button for Asking a new Question
  

2. User Category Page, this lists the following features:
  - User - can ask and answer questions
  - Moderator - can close, re-open, mark a question resolved etc. A certain upvotes-downvotes promotes a user to Mod role
       When the quesion posed gets a right answer -it can be closed by mod
       Closing a question
        - sufficient answer (say with 25 upvotes)
        - original requestor (asker) selects an answers
        - mod approves answer   
  - Admin - Those who have admin rights on the website
  
  
3. User Page - This Comes up when we Click on username and shows the below information
  - User name
  - Photo - any if uploaded by user
  - location
  - Favorite animal
  - User Category
  - Questions post - a drop down list of questions, which can be scrolled through and selected to view its answers page
  - total posts, questions posed, answers and number of upvotes and downvotes

4. Question Category Page
  - Lists All The Categories
  - Only Admin And Mods Have Access To Add Or Remove


Extra Features
  - User Picture Upload
  - Spam Detection/Security Feature
  - Deleting Repeated Questions
  - encrypt password - crypto hashing
  

All team members are requested to search for an open source code which allows us to rate the answers etc.
Something which is similar to our requirements. This will save us a lot of effort and we need not reinvent the wheel.

Next meeting date: 26-Jan-2018
*************************
26-Jan Meeting
Assigned page outline task to members, meet with TA to go over requirements, scheduled next work meeting on 29th of Jan

*************************
29-Jan Meeting
 Minute meeting (tl;dr): Going over the different pages of the website and trying to identify the features we wanted to create in order to come up with issues in the near future Also talks of assigning stories (navbar, dashboard page, question page, profile page, topic page, sign up page, etc.) to people and then seeing which parts need extra help from specific people

************************
2-Feb Meeting

- Merged some changes from different team members
- Grouped team members in to pairs or sub-teams
 - Assigned different tasks to sub-teams
- Decided on next meeting date

************************

9-Feb Meeting
Showed the Website after first-half of Sprint 2 : 
- Creating questions
- Creating Answers
- Accepting/Declining Answers (FE only)
- Dashboard - Display Questions

Talk about what everyone should do : 
- Add Tags for user stories
- Finalize the Story points for stories
- Separate stories into tasks and assign them accordingly.
- Enter Meeting minutes
- Set up GitHub Project

Started to make Sprint 3 Stories : 
- User page
- Notifications
- Edit Q&A
- Delete Q&A
- Search Questions
- Tags (Categories) (sorting by <-)
- Setting up Q tabs
- Forget Password(Email) (Sprint 4?)

***********************
Meeting Date: Feb-11-2018
Time: 9 am to 9.30 am
Location: Online (Slack + Hangout)

- Quick updates by each team member
- Reassigned some work to members having some bandwidth
- Update: Sprint 2 tasks are almost complete, some minor changes remain


****************************************

16-Feb Meeting
Time: After TA meeting
Location: JSM Room
Attendance: All team 

- Devided tasks for each member for new sprint
- Discussed user story points, velocity
****************************************
19-Feb Meeting (Spring Break)

Time: 9 am to 9.30 am
Location: Online (Slack + Hangout)

- Quick updates by each team member: Wrapping up unfinished tasks for sprint 2 (i.e. travis and accepting/refusing answers)
- Assign in depth tasks for each user stories: see issues, user stories for specific details
- Assign priority to each user stories

****************************************
26-Feb Meeting minute 
Time: Entire day
Location: Online (Slack + Hangout)
Participant: 6/8 of the team

Slack Scrum meeting

- Round of table where each team made discussed what they have done, will do and tasks dependencies 
- Updates on project progression
- User story: 1,3,5 in progress. Other user starting pending start.

Meeting is available on wiki-> slack scrum meeting

****************************************
2nd-March Meeting minute 
Time: 12:30 pm - 1pm
Location: JSMB
Participant: Entire team

2 For sprint 3 (deadline Wednesday 7th of March), every team members are responsible for the following:
1) Implement user stories acceptance test for tasks they have worked on: https://docs.google.com/document/d/1Am6W38YTZPNZs9ym6QkgbT-exL8RtoOapZFo_rFJ3Zg/edit?usp=sharing

2) Add continuous integration test for each every commit. @Jonathan Cournoyer will provide a tutorial on how to add test soon.

3) Reference tasks on every commit log.

4) Coding style enforcement: Add a descriptive comment in the top section of codes written.

5) Attend next SLACK meeting on Monday the 5th of March where we will discuss planning for next sprint.

6) Add your tasks in the issue section of Github, similarly to Sprint 2. (edited)

****************************************
5th March Meeting minutes
Time: Entire day
Location: Online (Slack + Hangout)
Participant: 6/8 of the team

Assigned high priority tasks to team members

High priority tasks that we'll need to do by the end of this print:

*#1 - 0.5 points:* Create testing/validation (see Jonathan's link). 2-4 people should be working on this. 
@Sumit Bharti, since you finished your user story, would you be available to work on this? 
@Jonathan Cournoyer, would you mind continuing your work on composer and adding some tests?
I will also be work on this.

*#2 - 0.5 points:* Planning for next sprint. Please add your user story ideas at the end of the google doc (link below)

*#3- 0.5 points:* Acceptance test. All members, please add your acceptance test to the google doc below. Use this format: https://en.wikipedia.org/wiki/Acceptance_test%E2%80%93driven_development
 
*#4- 0.5 points:* Architecture block diagram. I'll be working on this.

*#5- 0.5 points:* Coding style enforced. Please make sure that the following criteria are meet in your current user story code. 
For HTML: https://marcobiedermann.github.io/html-style-guide/
For PHP: https://github.com/jupeter/clean-code-php
Additionally, 1-2 people needs go over the code and make sure past code respect these guidelines.

*************************************************************
Meeting of the 9th of March after tutorial with TA 

- Assigned Tasks to all members (Refer to the user stories)
- Discussed fixes for old task from acceptance test results 
This refers to User story 4.8 including things such as security for resetting a password, proper up-voting numbers, etc
- Allocated story points to some user stories
Discussions on how many people on which user stories based on story points. 
- All members present (YAY)

**************************************************************
12th March Meeting minutes Time: Slack Hangout-All day

-Discussed whether the user stories were too big on their own, will modify in the future is proven true

-Discussed User Story 4.4 Sumit needs general help with how to approach the problem. Ming and Jessica agree to help once they have enough time

-Discussed the pseudo-code for Eric's user story about following users

-Discussed the notifications for questions when following: should it be on all the answers? comments?

-Discussed the user-page: Fix the bugs, add a picture(imported? generated? icons?)

-Discussed Moderator story: combine with captcha/anti-spam, delete blab, and user types either 0 or 1

***************************************************************
16th March Meeting minutes Time: After tutorial

-Discussed sprint3 grade (No more missing references, make corrections in formatting, overall review)

-Discussed the upcoming report and sprint4
Making sure to add the task risks, hours, etc
Did we do enough? So far we always do
Make sure to have meetings and take notes (Hard to remember what was discussed)
Change the names of our files for more appropriate ones
Fix the separate folders problem, AWS does not like separate folders...

-Update on the user-story 4.8 tasks (coming along)
-Try finding a URL Okapi.ca or other with hackathon things
-Discussed US 4.7 -> settings
Settings for the user including email visibility, anonymous status, generate which questions to see on sign in

-Filled in others on what they missed during Wednesday lecture

*******************************************************************
19th March Meeting minutes Time: Hangout - All Day

-Security Questions fixed for resetting password
-Still needing help for rich text editor user story (Seem to be proven difficult)
-Discussed if changes with the workloads were needed
-General update of peoples progress
US 4.7 has been started, merge request for 4.8 task 5 has be given

*******************************************************************
23rd March Meeting
- Planned for release, final project documentation and presentation
- Retrospection on sprint 4: final fixes and patches. Recommendations on new style guidelines. 
- Last modifications before merging styling refactoring patch. 

Multiple meetings post-sprint 4 for presentation and report
- Present to every optional tutorial session
- Scrum meeting to distribute tasks every tuesday of the week
- Meeting on 4/16/2018 to practice for presentation