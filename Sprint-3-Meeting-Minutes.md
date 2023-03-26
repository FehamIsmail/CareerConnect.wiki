# Meeting #1

### Meeting Date: Mar. 10, 2023
### Duration: 90 min

### Attendees: **Abdel, Hakim, Ismail, Zakaria**

### Agenda:
1. Split user stories between different members of the team
2. Discuss the workflow of features
3. Discuss potential changes to models
4. Clarify communication problems between frontend-backend

### Action Items and Assignee:
1. Handle embedded pdf documents **(Ismail)**
2. Expand student details on click for employer view of candidates **(Hakim)**
3. Modify the models with more fields **(Abdel & Zakaria)**

### Decisions Made:
* 3 phases for employee selection
* Employer will see candidates in a single page, with embedded pdf docs for cover letter and CV
* Will not make a student profile page as if it was a social media app
* Will discuss integration testing in next meeting

### Meeting Master: **Hakim**

***

# Meeting #2

### Meeting Date: Mar. 22, 2023
### Duration: 180 min

### Attendees: **Abdel, Hakim, Ismail, Zakaria**

### Agenda:
1. Connect backend and frontend for some features
2. Test with Postman as a team to resolve authentication problems
3. Determine the general workflow of remaining features
4. Talk about integration testing and what we will use
5. Select 3 potential new features for the project

### Action Items and Assignee:
1. Fix Abdel's connection problem with the frontend (see .json file) **(Ismail & Abdel)**
2. Redirect to login page after registering instead of home page **(Ismail & Hakim)**
3. Add password requirements for the user to know what a valid password is **(Ismail & Hakim)**
4. Fix Hakim's backend problems **(Hakim & Zakaria)**
5. Add job status information to a job posting **(Abdel)**
6. Create middle table in DB to make a relation between job and Application through the Status of the job **(Zakaria)**


### Decisions Made:
* When anyone makes a change in the backend, they must go through **Zakaria** first
* Only one person should make migrations
* Integration testing questions must be asked to the TA before we start that
* When an employer posts a job, status automatically changes to "Open".
* When an employer wants to select candidates, it is done in 3 phases.
1- Select the candidates that go to interview 
2- Select the candidates that pass the interview 
3- Select the candidates that will receive an offer.
* 3 New proposed features
1.  An employer can refer a candidate that applied to one of his jobs, to another employer or to another of his own job positions. The student would need to allow such recommendation to happen in his account settings.
2.  Allowing the linking of a CareerConnect account with another AUTH provider like Google, Facebook or Microsoft to allow for an easier connection process.
3.  Adding jobs to favorites/shortlist.

### Meeting Master: **Zakaria**

***
