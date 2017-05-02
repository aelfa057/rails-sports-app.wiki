## Meeting 9: Informal status update

**What has been done since last meeting**
* The functional components from phase 2 have been completed
  * Testing is almost complete and will be done shortly
* Phase 3 design/development has begun
  * Ramy focusing on User Interface features
  * Ali Focusing on functionality of the component

**Looking Ahead**
* Final week before submission of project is required
* Heroku Link will be finalized and delivered on May 10
* Phase 3 implementation/Testing needs to be completed by the end of the week
* Phase 2 testing will be completed within the next 2 days 

## Meeting 8: April 17

**Project Status**
* Phase 1 is complete (all functionality and testing)
* Phase 2 is currently in progress
  * Team component is complete, match component is nearing completion
    * Once these features are complete, we will begin unit and integration testing for these components.
* Phase 3 discussions have begun to take place
  * What validations the model will have
  * Libraries we will use for easy styling

**Looking Ahead**
* Main goal right now is to complete the functionality for phase 2 so testing can begin
* We must include some sort of UI testing (ex: selenium or built in rails UI tests)
* Status updates will be given as the course nears the end (classes are over)
* Final submission date is **May 10**


## Meeting 7: March 10

**What has been done since the last meeting?**
* Mostly Backend functionality
  * Created all models(validations dependencies associations)
  * Created all tables and migrations for match, team, and team member tables
  * Began creating views for the team features (team creation, deletion, indexing, and showing)
  * Completed the routing functionality for page navigation

**Looking Ahead**
* Completing baseline features
  * Users should be able to perform main use cases
    * Login feature that leads to user dashboard.
    * From the dashboard, the user should be able to create a team, create a match, join a team
  * We want to add in a "team captain" feature that allows the captains of teams to perform certain actions (i.e. match reporting, initiate challenge, accept/decline challenge etc.)
  * Unit testing will begin on the available models.
  * Following the unit testing, we will begin integration testing of the main features/use cases 

## Meeting 6: March 3

**What has been done since last meeting?**
* Wiki Updates
  * Software Architecture Page
  * Meeting Minutes
  * Design Pages
* Code
  * Sessions to handle Login/Logout feature
  * Admin User functionality to simplify DB testing
  * Page Routing
  * Team/Event model implementation has begun (not completed)
  * Circle CI functioning properly
* **Meeting with customer**
  * Would like us to hold off on UI design
  * Will provide more detailed designs (with colour, pictures etc.) based off original designs

**Looking Ahead**
  * Independent feature testing
  * Implement functionality for integrating separate features
  * Integration testing

## Meeting 5: February 24

**NO MEETING READING WEEK**

## Meeting 4: February 10

**What has been done since last meeting?**
* Implemented Continuous Integration using Circle CI software
* Began implementing application theme (Toolbar, Login Page etc.)
* Began implementing DB functionality (user models and validations)
  * Look into using third party DB software such as Google Firebase (Could make DB maintenance easier)
* Updated Wiki:
  * Professor Meeting Minutes
  * Configuration Setup (found in read-me)

**Looking Forward**
* Remember to make code commits weekly for review.
  * Preferably when a feature is complete but there should be a commit atleast once/week for each collaborator
* Complete Login functionality as well and start thinking about page routing
  * Session control, Admin control, and what should the user see when they log in?
* Ramy is working on back-end, Ali is working on front end; Begin linking these components to each other

## Meeting 3: February 3

**What has been done over the last week?**
* Environment Setup
* Made the application "Production ready" using Heroku 
* Created detailed UI designs of various pages on the website.

**Looking Ahead**

* Update Github Wiki
  * Read-me file on github needs to be updated to reflect the configuration process for our application
  * If a developer wanted to join our team, the read-me file should display exactly how to setup environment so he/she can    contribute right away
  * Add design Pictures - Either scan drawings or use software (Balsamiq, Adobe Experience Design)
  * Add project plan

**Begin first iteration**
* Look into dynamic attributes for statistics
* Begin developing backend for User Registration
* Begin developing backend for Events





## Meeting 2: January 25

**Informal Meeting**
* Learn course requirements
* Sign and submit necessary forms for registration
* Discuss course requirements, deliverables, and processes 


## Meeting 1: January 18 

**What is the project?**

We would like to develop a sport networking application that will allow users to connect with other users based on their sporting interests. For this course, we would like to develop the web platform of the application for this course with the main features fully functional.

**Feasibility**

The course runs until April 22nd so developing the entire application in three months is not a realistic goal. We should establish a set of key features that would result in a functional prototype at the end of the course. Along with the development of application features, we should be testing as we develop. The grading of the course will be based on measurable progress and not the completion of the project.

**Technologies** 

The web platform will be developed using the ruby on rails framework. The framework uses front end technologies HTML, CSS and JavaScipt,s and uses ruby for the backend. We will use Circle CI for continuous integration and Heroku for our server. The development will be done in the Cloud9 IDE and we will sync our project with this Github repository. We will also be integrating Zenhub into our wiki for bug tracking.