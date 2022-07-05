# Feature Summary

For the features, we decided to organize them by pages (like a sitemap) so that is easier to understand the flow of the system by how the website will be structured

|ID |Feature |Priority| Status|
| --- | --- | --- | --- |
| 1 |Cohorts Page | P0 | Completed|
| 2 |Users Page | P0 | Completed|
| 3 |Deadlines Page | P0 | Completed|
| 4 |Deadline Details Page | P0 | In progress|
| 5 |Sign In Page | P0 | Completed|
| 6 |Reset Password Page | P1 | Completed|
| 7 |Change Password Page | P1 | Completed|
| 8 |Projects List Page | P1 | In progress|
| 9 |Project Details Page | P0 | In progress |
| 10 |Project Gallery Page | P1 | Blocked (Requires submissions)|
| 11 |Staff Page | P2 | Completed|
| 12 |Student Dashboard | P0 | Next milestone|
| 13 |Adviser Dashboard | P0 |  Next milestone|
| 14 |Mentor Dashboard | P0 |  Next milestone|
| 15 |Administrator Dashboard | P0 |  Next milestone|
| 16 |Applications Page | P3 | Next milestone|
| 17 |Forum Page | P2 | Next milestone|
| 18 |Profile Page | P2 | Completed|

# Feature List with User Stories

### Student Dashboard [P0]

1. - [ ] As a student, I can view all my upcoming deadlines and their due dates 
2. - [ ] As a student, I can submit my answers to evaluation or deadline forms
3. - [ ] As a student, I can edit my answers submitted answers before the due date
4. - [ ] As a student, I can view my evaluations from other teams
5. - [ ] As a student, I can view submissions from other teams in my evaluation group

### Adviser Dashboard [P0]

6. - [ ] As an adviser, I can view all the projects that I am responsible for and their submissions
6. - [ ] As an adviser, I can evaluate submissions of the projects I am responsible for 
8. - [ ] As an adviser, I can submit my answers to evaluation or deadline forms'
9. - [ ] As an adviser, I can edit my answers submitted answers before the due date
10. - [ ] As an adviser, I can view the milestone submissions of all the teams that I am responsible for
20. - [ ] As an administrator, I can view all evaluation responses identify which teams have yet to submit
21. - [ ] As an adviser, I can view the peer evaluations submitted by the teams I am responsible for
22. - [ ] As an adviser, I can create evaluation groups for projects that I am responsible for
23. - [ ] As an adviser, I can edit the evaluation groups that I had created
24. - [ ] As an adviser, I can delete the evaluation groups that I had created

### Mentor Dashboard [P0]

16. - [ ] As a mentor, I can view the milestone submissions of all the teams that I am responsible for
11. - [ ] As a mentor, I can view prospective projects and decide whether or not to mentor them

### Administrator Dashboard [P0]

18. - [ ] As an administrator, I can view all submissions for all deadlines

### Projects List Page [P1]

19. - [ ] As an administrator, I can view the level of achievement, students, advisers and mentors of all projects
13. - [ ] As an administrator, I can delete projects
14. - [ ] As an administrator, I can view the submissions of all projects

### Project Details Page [P0]

22. - [ ] As a student, I can view my project's details
9. - [ ] As an adviser, I can modify my project's details change their level of achievement
11. - [ ] As a mentor or adviser, I can view all the projects that I am responsible for

### Project Gallery Page [P1]

25. - [ ] As a user, I can view all projects' posters and videos across all levels of achievement and cohorts
2. - [ ] As a user, I can search and filter projects and their projects

### Staff Page [P2]

27. - [x] As a user, I can view all staff involved in Orbital across all cohorts and get their contact information

### Cohorts Page [P0]

28. - [x] As an administrator, I can add new cohorts with specific start and end dates
2. - [x] As an administrator, I can view all cohorts as well as their respective start and end dates
3. - [ ] As an administrator, I can edit the start and end date of cohorts
4. - [ ] As an administrator, I can delete cohorts

### Users Page [P0]

32. - [x] As an administrator, I can view roles of all accounts
2. - [x] As an administrator, I can create new accounts with roles in current or future cohorts
3. - [x] As an administrator, I can batch create new accounts with student role in current or future cohorts
4. - [ ] As an administrator, I can batch add the adviser role to existing users in current or future cohorts
5. - [x] As an administrator, I can add roles to existing accounts in current or future cohorts
6. - [ ] As an administrator, I can delete roles from existing accounts in current or future cohorts
7. - [x] As an administrator, I can edit the role information of existing accounts in current or future cohorts
8. - [x] As an administrator, I can select an account to preview the website as

### Deadlines Page [P0]

40. - [x] As an administrator, I can add new deadlines with due dates
13. - [x] As an administrator, I can view all deadlines by cohort
16. - [x] As an administrator, I can edit the due date of deadlines
16. - [x] As an administrator, I can delete deadlines

### Deadline Details Page [P0]

44. - [ ] As an administrator, I can view a deadline's forms
14. - [ ] As an administrator, I can add forms (a list of questions)
15. - [ ] As an administrator, I can choose which questions should be anonymous
17. - [ ] As an administrator, I can edit the forms of any future deadine

### Profile Page [P2]

48. - [x] As a user, I can view any user's profile details
27. - [x] As a user, I can edit my own user profile details

### Sign In Page [P0]

50. - [x] As a user, I can sign into the platform

### Reset Password Page [P1]

51. - [ ] As a user, I can reset my password which emails me the new generated password

### Change Password Page [P1]

52. - [ ] As a user, I can change my password by using my old password 

### Applications Page [P3] (KIV)

53. - [ ] As an aspiring orbitee, I can submit my proposal directly via Skylab
36. - [ ] As an administrator, I can view all submitted proposals
37. - [ ] As an administrator, I can accept or reject proposals

### Forum Page [P2] (KIV)

56. - [ ] As an administrator, I can delete posts which violate rules or protocols
27. - [ ] As a user, I can create posts on the forum
28. - [ ] As a user, I can edit my posts on the forum
29. - [ ] As a user, I can delete my posts on the forum
30. - [ ] As a user, I can comment on forum posts
31. - [ ] As a user, I can edit my comments in forum posts
32. - [ ] As a user, I can delete my comments in forum posts
33. - [ ] As a user, I can directly access the profiles of the author or commentors of the post I am currently viewing
34. - [ ] As a user, I can search and filter posts

___

# Timeline

### Sprint 1 (9 May - 22 May)

#### 1. Initialize Codebase :heavy_check_mark: 
- [x] Create Next App
- [x] Set up Material UI and global css file
- [x] Create Express App
- [x] Set up project folder structure
- [x] Set up config files
    - [x] Next
    - [x] Typescript
    - [x] Eslint
    - [x] Prettier

#### 2. Authentication :white_check_mark: **[1 subtask remaining]**
- [x] Create Firebase app
- [x] Create user data schemas and tables in Prisma
    - [x] Users
    - [x] Students
    - [x] Mentors
    - [x] Advisers
    - [x] Facilitators 
- [x] Set up users endpoints to allow user creation in Prisma
- [x] Set up auth context on client side
    - [x] User data state
    - [x] User data loading state
    - [x] Sign in function
    - [x] Sign out function
    - [x] Reset Password function 

#### 3. Reausable UI Components :heavy_check_mark: 
- [x] Responsive navbar
- [x] Footer
- [x] Button
- [x] Typography
- [x] Form controls
    - [x] Select
    - [x] Radio
    - [x] Input

### Sprint 2 (23 May - 8 June)

#### 4.  Landing Page :heavy_check_mark:
- [x] About Orbital section
- [x] Create projects schema and table in Prisma
- [x] Seed past project data into Prisma
- [x] Set up projects endpoints on server side to provide projects data
- [x] Connect to projects endpoints on client side to receive projects data

#### 5. Staff Page :heavy_check_mark: 
- [x] Set up staff endpoints on server side to provide staff data
- [x] Grid display for all staff
- [x] Tabs to filter staff by role
- [x] Cohort selector 
- [x] Search input for search by string matching
- [x] Connect to staff endpoints on client side to receive staff data

#### 6. Projects Page :heavy_check_mark: 
- [x] Create projects schema and table in prisma
- [x] Seed past projects data into Prisma 
- [x] Set up projects endpoints on server side to provide projects data
- [x] Grid display for all projects
- [x] Tabs to filter projects by level of achievement
- [x] Cohort selector 
- [x] Search input for search by string matching 
- [x] Connect to projects endpoints on client side to receive projects data

#### 7. Profile Page :heavy_check_mark: 
- [x] Set up user endpoints on server side to provide  data of a specific user
- [x] Set up user endpoints on server side to allow updates to the data of a specific user 
- [x] Display user info
    - [x] Name
    - [x] Profile picture
    - [x] Team
    - [x] Contact info
- [x] Allow users to edit their own profiles 
- [x] Connect to user endpoints on client side to receive data of a specific user
- [x] Connect to user endpoints on client side to send updated data of a specific user

### Sprint 3 (9 June - 22 June)

#### 8. Users Page :white_check_mark: **[1 subtask remaining]**

- [x] Set up user endpoints on server side to provide data of all users
- [x] Set up administrator endpoints to allow updates to the role of a specific user
- [x] Set up administrator endpoints to allow updates to the role of a batch of users
- [x] List display of all users
- [x] Allow administrators to edit user roles individually
- [x] Allow administrators to edit user roles in batches 
- [x] Allow administrators to create a new user with a specific role
- [x] Allow administrators to preview the website from the perspective of any specific user
- [x] Connect to user endpoints on client side to receive data of all users 
- [x] Connect to user endpoints on client side to send updated role of a specific user
- [x] Connect to user endpoints on client side to send updated role of a batch of users

#### 9. Deadlines :heavy_check_mark:

- [x] Create questions schema and table in Prisma
- [x] Create options schema and table in Prisma
- [x] Create deadlines schema and table in Prisma
- [x] Set up deadlines endpoints on server side to provide milestone data 
- [x] Set up deadlines enpoints on server side to allow creation of deadlines
- [x] Set up deadlines endpoints on server side to allow updates to data of deadlines
- [x] Set up deadlines endpoints on server side to allow deletion of deadlines
- [x] List display of all active deadlines with the option to view
- [x] Give administrators the option to edit and delete active deadlines 
- [x] Viewing a milestone displays all its deadlines and deliverables (forms)
- [x] Connect to deadlines endpoints on client side to receive milestone data
- [x] Connect to deadlines endpoints on client side to send updated milestone data
- [x] Connect to deadlines endpoints on client side to delete future deadlines

#### 10. Info Page :heavy_check_mark: 
- [x] Add a link to [orbital.comp.nus.edu.sg](orbital.comp.nus.edu.sg)

### Sprint 4 (23 June - 8 July)

#### 12. Projects :white_check_mark: 
- [ ] Set up projects endpoints on server side to allow updates to details of projects
- [ ] Set up projects endpoints on server sdie to allow deletion of projects
- [ ] Connect to projects endpoints on client side to send updated project data
- [ ] Connect to projects endpoints on client side to delete projects
- [ ] List display of all projects in Projects List page
- [ ] Viewing a project's details in Project Details page shows level of achievement, submissions, students, mentor(s) and adviser(s) of the project 
- [ ] Allow advisers and administrators to edit level of achievement in Project Details Page
- [ ] Allow administrators to delete projects in Projects List Page

#### 13. Cohorts Page :heavy_check_mark:
- [x] Create cohorts schema and table in Prisma
- [x] Set up cohorts endpoints on server side to provide cohorts data
- [x] Set up cohorts endpoints on server side to allow updates to data of cohorts
- [x] Set up cohorts endpoints on server side to allow deletion of cohorts 
- [x] List view of all cohorts showcasing start and end date 
- [x] Allow administrator to edit start and end date of cohorts
- [x] Allow administrator to delete cohorts 
- [x] Connect to cohorts endpoints on client side to receive cohorts data
- [x] Connect to cohorts endpoints on client side to send updated cohort data
- [x] Connect to cohorts endpoints on client side to delete cohorts 

#### 14. Deadline Details Page :white_check_mark: 
- [ ] Set up deadlines endpoints on server side to provide due date and description of deadlines
- [ ] Set up deadlines endpoints on server side to allow updates to due date and description of deadlines
- [ ] Set up deadlines endpoints on server side to allow addition of questions to a deadline
- [ ] Set up deadlines endpoints on server side to allow deletion of questions from a deadline
- [ ] Set up deadlines endpoints on server side to allow updates to questions of a deadline and their type
- [ ] Set up deadlines endpoints on server side to allow addition of options to questions of a deadline
- [ ] Set up deadlines endpoints on server side to allow updates to the options of questions of a deadline
- [ ] Set up deadlines endpoints on server side to allow deletion of options from questions of a deadline
- [ ] Display due date, description, questions (together with respective options) of a deadline
- [ ] Only allow administators to access this page
- [ ] Connect to deadlines endpoints on client side to receive deadline details
- [ ] Connect to deadlines endpoints on client side to update deadline details
- [ ] Connect to deadlines endpoints on client side to add questions to deadlines
- [ ] Connect to deadlines endpoints on client side to delete questions from deadlines
- [ ] Connect to deadlines endpoints on client side to update questions and question types
- [ ] Connect to deadlines endpoints on client side to add options to questions of a deadline
- [ ] Connect to deadlines endpoints on client side to update options to questions of a deadline
- [ ] Connect to deadlines endpoints on client side to delete options to questions of a deadline

### Sprint 5 (9 July - 22 July)

#### 11. Submissions :heavy_check_mark: 
- [x] Create answers schema and table in Prisma
- [x] Create submitter schema and table in Prisma
- [x] Create submissions schema and table in Prisma
- [ ] Create evaluation groups schema and table in Prisma
- [ ] Set up submissions endpoints on server side to provide evaluation group data
- [ ] Set up submissions endpoints on server side to allow updates to evaluation groups
- [ ] Set up submissions endpoints on server side to allow deletions of evaluation groups
- [ ] Set up submissions endpoints on server side to allow submission of answers
- [ ] Set up submissions endpoints on server side to allow updates to submitted answers
- [ ] Create UI components for each question type
- [ ] Render the correct components in the correct order for deadlines

#### 15. Student Dashboard

#### 16. Mentor Dashboard

#### 17. Adviser Dashboard

### Sprint 6 (23 July - 8 August)

#### 18. Migration

#### 19. Deployment 