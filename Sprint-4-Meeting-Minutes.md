# Meeting #1

### Meeting Date: Apr. 1, 2023
### Duration: 120 min

### Attendees: **Abdel, Hakim, Ismail, Zakaria**

### Agenda:
1. Discuss the implementation of extra features
2. List all the remaining tasks and found bugs/defects
3. Discuss the problems associated with wrong status codes in responses and whether we fix or not
4. Decide how the testing will happen
5. Decide what to use for static analysis and CI pipeline (Jenkins or something else)
6. Talk about the presentation, not too much details.

### Action Items and Assignee:
1. The implementation of notifications in previous sprint (email) WAS the extra feature, therefore we need to make notifications in-app **(Abdel-Ismail)**
2. Implement social sign in with Google GitHub and Facebook **(Ismail-Zakaria)**
3. Fix frontend bugs **(Ismail-Hakim)**
4. Frontend conducts its testing **(Hakim-Ismail)**
5. Backend conducts its testing **(Abdel-Zakaria)**
6. Start looking into how to integrate analysis and ci tools **(Abdel)**

### Decisions Made:
* Will not worry about the status codes as they do not have a major impact on the website, will only change them if there is the time
* Will use SonarCloud for the static analysis
* Will use CircleCI for the CI/CD tool because it is easier than Jenkins. Jenkins requires more configuration and work. Further, Jenkins is an on-premise (local) tool, not like CircleCI that is on the cloud.
* Will prepare presentation in next meeting 

### Meeting Master: **Abdelkader**

***

# Meeting #2

### Meeting Date: Apr. 10, 2023
### Duration: 30 min

### Attendees: **Abdel, Ismail**

### Agenda:
1. Setup SonarCloud with GitHub
2. Setup CircleCI with our repo
3. Look into giving more rights to Abdel

### Action Items and Assignee:
1. Direct the rest of the team to login and check their access to the pipeline, as well as the static analysis tool **(Abdel)**
2. Try to give more rights to Abdel on the GitHub repo (shared ownership?) **(Ismail)**
3. Link SonarCloud to Pipeline, so that the static tests get run in the pipeline, not necessarily just on GitHub **(Abdel)**
4. Access Sonar and CircleCI **(Hakim-Zakaria)**

### Decisions Made:
* NONE

### Meeting Master: **Abdelkader**

***

# Meeting #3

### Meeting Date: Apr. 11, 2023
### Duration: 180 min

### Attendees: **Abdel, Hakim, Ismail, Zakaria**

### Agenda:
1. Prepare PowerPoint
2. Decide what features to demo
3. Explain how pipeline and ci tools work **(Abdel)**

### Action Items and Assignee:
1. Fix candidate selection frontend problem **(Hakim-Ismail)**
2. Fix small bugs found **(Zakaria)**
3. Finish the PowerPoint **(Abdel)**
4. Help Hakim and Abdel login after the changes made by social auth **(Ismail)**

### Decisions Made:
* Will showcase employer being able to view candidates, selecting candidates and the students receiving an email when their status changes
* Hakim will introduce in the presentation
* Zakaria will talk about the safety and the database
* Ismail will talk about the architecture and the frameworks
* Abdel will demo the features, talk about the takeaways and close the presentation

### Meeting Master: **Abdelkader**

***

