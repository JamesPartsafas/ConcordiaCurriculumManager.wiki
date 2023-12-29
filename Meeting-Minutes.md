This wiki page details all meeting minutes.
# Meeting #1: September 9, 2023 - 9:00
**Participants**

James Partsafas, Ghaith Chrit, Agnes Croteau, Zi Hao Tan, Daniel Soldera, Marc Eid, Roger Sioufi, Eyad Al Sweidan, Kenny Phan

In this first meeting, we introduced the project proposal to everyone. We are building a better version of the Concordia Curriculum Management System (CCMS) of Concordia University. This project will be named Concordia Curriculum Manager (CCM).

We discussed the tech stack and each other’s preferences.

**Frontend** (Eyad, Kenny, Daniel, Agnes, Marc, Roger, Zi Hao, Tony)
* React (Typescript)

**Backend** (James, Ghaith, Kenny, Agnes, Eyad, Marc, Roger, Zi Hao, Tony)
* Express or Nest.js (Typescript)

**Database** (James, Ghaith)
* Postgres

We distributed some starter tasks to everyone:

* Project overview, stakeholder signing: James
* Set up backend: Ghaith
* Mockup: Daniel
* Set up frontend: Marc, Eyad (create react project, set up routing, axios, general file structure, overall architecture, some base styles, end to end tests, config files, state management, etc) (for state management, up to you if you want a specialized library or just useContext hooks on the global level)
* Set up CI: Tony (get tests running on PR and merge to main), ask Daniel for help if necessary
* Figure out where to host: James, Ghaith
* Write user stories, set up github: Kenny, Zi Hao
* Project milestones document: Agnes (but not the domain diagram)
* Domain diagram (of courses, curriculum, users, admins, etc): Agnes
* Parse course dataset to DB: Roger

Due Date: September 15

***

# Meeting #2: September 15, 2023 - 14:00

**Participants**

James Partsafas, Ghaith Chrit, Agnes Croteau, Zi Hao Tan, Daniel Soldera, Marc Eid, Roger Sioufi, Kenny Phan, Tony Yang

During this meeting, we discussed everyone's progress, in summary, everyone has more or less accomplished their task. We also created new tasks and distributed them within the team.

*Task Division for this Sprint*
- James
  - Get login working on frontend
  - Set up endpoint to return course data and endpoint to create change course dossier and add course dossier, also add groups
- Ghaith
  - Login system working with JWT and user roles with pre-seeding of users
  - Dockerize app, make sure frontend loads on any url 
- Agnes
  - Create a course browser page (if you have initiator role, clicking on one of them brings you to edit page) (Also have a “Create course button”)
  - Finish milestone document
- Zi Hao
  - Set up endpoint to return dossiers that you’ve submitted and and frontend where they’re all listed 
  - Finalize the user stories and write the issues in Github 
- Daniel
  - Get login working on frontend
  - Continue on mockup
- Marc
  - Get login working on frontend
  - Look into potentially using Swagger 
- Roger
  - Set up frontend to add/edit course
  - Get navbar, footer, and page titles working 
- Kenny
  - Finalize the user stories and write the issues in Github 
  - Create script to reference courses to themselves
- Tony
  - Set up endpoint and page for admins to add/remove users from group and give users initiator role
    - Do the same bur for group masters
  - Finish CI, make sure it runs ESLint 
- Eyad
  - Set up endpoint to return dossiers that you’ve submitted and and frontend where they’re all listed 

Due Date: September 27

***

# Meeting #3: September 22, 2023 - 14:00

**Participants**

James Partsafas, Ghaith Chrit, Agnes Croteau, Zi Hao Tan, Daniel Soldera, Marc Eid,  Kenny Phan, Tony Yang, Roger Sioufi, Dr. Ali Akgunduz.

***
Key takeaways:

1- A dossier can have multiple course changes/curriculum changes

2- Any user can initiate (so we can just give users initiator role by default when they sign up)

3- Only group masters can forward/reject/return

4- In each faculty, department, school there are admins (there are multiple layers of admins)


A dossier being a container of multiple changes is the big new info, but we can handle it.

The planner link is updated continually.

https://docs.google.com/document/d/13WGFbU38UDZB1ICjzlgQkoz-dcDv5yz7fY3MMA3lTh0/edit

# Meeting #4 September 29, 2023 - 14:00

Key Takeaways:

1- Reminder to specify sub tasks in stories using a checkbox.

2- Reminder to add # of story to each pull request.

3- Tasks for Sprint 2 were added to the planner.

4- After the implementation of CI/CD pipeline, tags must be added onto the pull requests to make the CI/CD tests work correctly to avoid linting errors.

# Meeting #5 October 6, 2023 - 14:00

Work progress updates were received from everyone.

1- James and Ghaith need to finalize a data model for curriculums

2- Agnes has set up the development environment and will be in contact with Eyad

3- Zi Hao and Kenny have set up the necessary dossier endpoints for this sprint

4- Tony has to advance on setting up groups

5- Marc and Roger will advance in their frontend tasks over the following days

6- James has set up role-based authorization on the backend

7- Ghaith has written and merged a new data seeder project

***

# Meeting #6: October 13, 2023 - 14:00

**Participants**

James Partsafas, Ghaith Chrit, Agnes Croteau, Zi Hao Tan, Daniel Soldera, Marc Eid,  Kenny Phan, Tony Yang, Roger Sioufi.

Not done:
- Groups backend
- Create favicon and title
- Crease course browser page
- Linking frontend with backend groups
- Frontned for course modifying

First release: iteration 4

For the next sprint:
- Deployment
- Create an endpoint to get all users + fix admin forms
- Create endpoint to get all info for a course
- Fix issue of crashing on 20 subsequent requests
- Make user email unique
- Fix bugs in group endpoints
- Group masters + add/remove endpoints for them
- Don't allow admins to be added to groups
- Create dossier details page
- Create edit/delete dossiers endpoints and link it to frontend
- Delete dossier button has black txt change it to white for styling
- In service for initiate course creation: check if existing course state is accepted
- Add logout functionality to header
- Handle navigation through the site (header, homepage->dossier, dossier->details, homepage) 
- Change navbar mockup
- put header on every page
- fix course page bugs
- modify course page
- on login/register, should haave a loading icon, thena  toast on successful login
- write frontend tests

***

# Meeting #7: October 20, 2023 - 14:00

**Participants**

Dr. Ali Akgunduz, James Partsafas, Ghaith Chrit, Daniel Soldera, Agnes Croteau.

Key takeaways : 

1- Stakeholder sign off (Drive).

2- Demo "add-course".

What the stakeholder notices:

- SSO?

- No visible dossier ID?

- Must see : prerequisites, corequisites, course outline (upload), rationale (see PDF examples), resources implications ($), notes (general comments).

- Add "Calendar" before "Description" (...)

- Standardization instead of "patchwork", i.e. on the printout we could have virtual links (traceable, massive trigger).

- Can delete courses too, example provided.

- Equivalent course and anti-req exist too...

- Next council meeting: 27th of October, EV-2.309, 2PM if anyone is interested to attend.

# Meeting #8: October 27, 2023 - 14:00

**Participants**

James Partsafas, Ghaith Chrit, Zi Hao Tan, Daniel Soldera, Marc Eid, Kenny Phan, Tony Yang, Roger Sioufi

In this meeting, we discussed the updates on the work progress of everyone, and assigned new work for everyone for Iteration 1 (Sprint 4)

- There is an issue with the navigation in the frontend caused by a race condition.

Work to be done for this upcoming sprint:

- Add JWT Data for InGroup and IsMasterOfGroups
- Seed course references
- Fix the add/modify course requests with new fields
- Implement add/remove member from group pages
- Fix frontend to correctly show manageable groups for group masters rather than all groups
- Create favicon and title
- Create endpoint to get data for a course
- Create endpoints for modifying and deleted CreateCourseRequests and ModifyCourseRequests
- Create endpoint for DeleteCourseRequest and implemenent frontend
- Fix login and register redirect bug (Race condition)
- Continue dossier details page
- Fix the CSS styling of all pages
- Fix the navigation bar and the landing page
- When removing a member from a group, it should also remove them from group master
- Create seed group data and sample users for each group
- Create endpoints for edit/delete groups
- Fix the frontend for create group page
- Fix issues with the my groups page
- Fix issues with course browser and course details page
- Write unit tests for the frontend

***

# Meeting #9: November 11, 2023 - 14:00

**Participants**

James Partsafas, Ghaith Chrit, Daniel Soldera, Agnes Croteau, Zi Hao Tan, Eyad Al Sweidan, Marc Eid, Kenny Phan, Tony Yang, Roger Sioufi

Key takeaways : 

1- Demo went well, nothing major came up.

2- Review of tasks (iteration 4) : discussed done, still in progress, carry over, etc.

3- Assignment of tasks for iteration 5 : this sprint goal is to finish the course requests (...).  

4- Internal due date for iteration 5 is the 29th of November.

5- Clarifications, explanations, miscellaneous questions and answers : as usual, the main reference for further details is :

[The planner](https://docs.google.com/document/d/13WGFbU38UDZB1ICjzlgQkoz-dcDv5yz7fY3MMA3lTh0/edit)

***

# Meeting #10: November 25, 2023 - 14:00

**Participants**

James Partsafas, Ghaith Chrit, Daniel Soldera, Kenny Phan, Zi Hao Tan

Key takeaways : 

1- Progress discussed for sprint 5; James, Ghaith, Kenny, Zi Hao have worked on their parts, Daniel will be finishing shortly.

2- UI discussed; the dossiers page will list the user's dossiers that are not yet submitted, then have a different table for dossiers under review, and a third table for dossiers requiring their review.

3- Plans for sprint 6 discussed and confirmed; In sprint 6, much work will be focused on dossier review process.

***

# Meeting #11: December 1, 2023 - 14:00

**Participants**

James Partsafas, Ghaith Chrit, Daniel Soldera, Agnes Croteau, Zi Hao Tan, Eyad Al Sweidan, Marc Eid, Kenny Phan, Tony Yang, Roger Sioufi

Key takeaways : 

1- Progress discussed for sprint 5; James, Ghaith, Kenny, Zi Hao have worked on their parts, Daniel will be finishing shortly.

2- UI discussed; the dossiers page will list the user's dossiers that are not yet submitted, then have a different table for dossiers under review, and a third table for dossiers requiring their review.

3- Plans for sprint 6 discussed and confirmed; In sprint 6, much work will be focused on dossier review process.

1- Discussed tasks that were completed in previous sprint - course requests pages still need to be finalized

2- Set goal for next sprint: create backend endpoints for the dossier review and discussion process

3- Assign work to every team member

Work for the following sprint:
- Do reject action on backend (James)
- Do return action on backend (James)
- Do forward action on backend (James)
- Modify IsDossierOwner policy to return true if either 1: the dossier is unpublished and the user is the initiator of the dossier or 2: the dossier is published and the user is a member of the current reviewing group. (Ghaith)
- Do backend of dossier discussion. The API endpoint needs to know the user sending the message, on behalf of what group they're messaging, and the message contents. (Ghaith)
- Create dossier review page. On this page, have the discussions displayed and an input to post a new message. (Kenny)
- Create dossier report backend endpoint (Zi Hao)
- Modify endpoint that returns your dossiers so that it now returns dossiers that belong to you or that are under review by a group you're a part of (meaning they need your review). (Zi Hao)
- Modify frontend dossiers page to show your dossiers you're working on, your dossiers under review, and the dossiers that need your review in 3 tables. (Daniel)
- Do the search bar functionality for add users (Daniel, Tony)
- Add equivalent courses and comments field to add-course and modify-course frontend (Roger)
- Do editing of add-course and modify-course requests. (Roger, Marc, Zi Hao)
- After submitting course creation/modification request, redirect to dossier details page. Also have Back button to return to dossier details (Roger)
- Add selectors to dossier details page to choose the approval pipeline. Users can choose the groups they want as reviewers and in what order reviews should happen. (Marc, Roger)
- On modification request, have the diff shown of old course vs new course. (Marc/Roger)
- Create endpoints for edit/delete groups (Tony)
- Make group names unique (Tony)
- Fix issues with my groups page not displaying correct groups (Eyad)
- Create edit/delete group pages/buttons (Eyad)
- Fix issues with course browser and course details page (Agnes)
- Style 404 page (Agnes)
- Write frontend tests for various components (Agnes, Eyad)

***

# Meeting #12: December 22, 2023 - 14:20

**Participants**

James Partsafas, Ghaith Chrit, Daniel Soldera, Agnes Croteau, Zi Hao Tan, Marc Eid, Kenny Phan, Roger Sioufi

Key Takeaways:

1. Dossier Review page has a pull request up, Ghaith is still working on his backend portion.

2. Fix for showing dossiers tables, and separate request to have a new page for requests requiring review, still awaiting backend from Zi Hau before Daniel Creates the new page based on the My Dossiers page.

3. Additional changes requested for add/edit course, in particular requiring some fields be fixed, not nullable and adding some missing fields to edit.

4. Went over review process for dossiers for clarity.

5. Slight edits made to planner to include additions from meeting.

Meeting lasted from 2:20 to 2:55pm on the 22nd of December, 2023


***

# Meeting #13: December 29, 2023 - 14:00

**Participants**

James Partsafas, Daniel Soldera, Agnes Croteau, Kenny Phan

In this meeting, we discussed the work done for Iteration 6, and we setup and assigned new tasks to everyone for Iteration 7.


Key Takeaways:

1. The project is well on pace to finish: course request & review functionalities are almost done.

2. In this Iteration 7, we will focus on finishing up the Course Requests Page, the Dossier Details Page, and the Dossier Review Page. We will start working on the Dossier Report Page.

3- Assign work to every team member:

***

# Meeting Minutes Contributors
* Meeting #1 : Kenny Phan
* Meeting #2 : Kenny Phan
* Meeting #3 : Agnes Croteau 
* Meeting #4 : Daniel Soldera
* Meeting #5 : James Partsafas
* Meeting #6 : Tony Yang
* Meeting #7 : Agnes Croteau
* Meeting #8 : Kenny Phan
* Meeting #9 : Agnes Croteau
* Meeting #10 : James Partsafas
* Meeting #11 : James Partsafas
* Meeting #12 : Daniel Soldera
* Meeting #13 : Kenny Phan