### ShareLink- Project Report

####[Hebrew Summary](https://drive.google.com/file/d/0B5DRcOMr5vulRVRTWVZLeHIyTTg/view?usp=sharing)
####[Presentation](https://drive.google.com/file/d/0B5DRcOMr5vulMGNTLVpmYjBTRHM/view?usp=sharing)

####A. Iteration 4 summary:<br>
[iter4 summary](https://drive.google.com/file/d/0B5DRcOMr5vulMDQzejdzcnQ1ejA/view?usp=sharing)

####B. Update project documentation documents:<br>
We've updated the following documents, and added changes according to comments written to us:<br>
[SDS - UPDATED](https://github.com/moranmo29/ShareLink/wiki/SDS)<br>
[Iter0 - UPDATED](https://github.com/moranmo29/ShareLink/wiki/iter0--ZFR)<br>
[Iter1 - UPDATED](https://drive.google.com/file/d/0B5DRcOMr5vulVVpMWG1zMnVjMWJ5OTJSZzZhSVZXY2p0SlRR/view) (adding a customer's opinion)<br>

**Product durability for various glitches**<br>
While working on the project we checked that the input is right according to our functions, for example:<br>
- Add a valid link - prefix http: //<br>
- Add only registered contacts<br>
- must fill empty fields critical<br>
- insert valid e-mail address in 'Home' page, without registration.<br>
<code>function validateEmail(email){</code><br> 
 <code>var re = /^([\w-]+(?:\.[\w-]+)*)@((?:[\w-]+\.)*\w[\w-]{0,66})\.([a-z]{2,6}(?:\.[a-z]{2})?)$/i;</code><br>
  <code>return re.test(email);}</code><br>
[to the file code - (line 65)](https://github.com/moranmo29/ShareLink/blob/master/web/static/js/index.js)

**Installation environment changes:**<br>
The use optimized web browsers - Working on every computer.

####C.The teamwork
**The division of work** - each team member task was divided into different coordination<br>
work for conventions Common parts, for example Graphic Design: maintaining a consistent<br>
look for all pages in the site.<br>
Example Round 1: Work as a team, on site display<br>
**Collaboration** - all staff members up to date on all pages missions,<br>
in case there is a need improve a page, a common task for the rest of becoming a member / s staff.<br>
**Control** -<br>
*Control code:*<br>
Control code by a staff member responsible for checking<br> correctness and beyond including all pages on the site.<br>
*General control:*<br>
Add / Modify assignments as needed, updating and coordinating with all<br>
of them and the like.<br>
Reflected in all rounds, an example of our experience:<br>
One of the tasks was to send a link rounds from a user who is not registered email -<br>
The task was initially set to one staff member, then another couple,<br> and finally we worked all until we got on the problem<br>
In conclusion, we think that teamwork is a better way to work.<br>

####D. Meeting goals
Every iteration our aim was to implement user-story to show the customer tangible progress,<br>  
we built all round tasks and according to the tasks that we have<br>
created and setting times, we managed to stand our targets.<br> 
Schedule hourly were not effective for us, but times by day - yes.<br>
We kept control and a more accurate estimate round after him.<br>
Tasks can be viewed on:
[Issues] (https://github.com/moranmo29/ShareLink/issues)

####E. Retrospective
#####Five main things we learned from the project:<br>

| #        |           Details                 |   
|----------|---------------------------------------|
|    1     |List comments - For every change at work we wrote a comment to the<br>other team members know what is being done |
|    2     | App Engine - work on a copy, after coordination<br>insert and synchronize source folder. | 
|    3     | Write questions in the chat of the project team- gitter. | 
|    4     |  Create a list of bugs online with the appropriate permissions.| 
|    5     | Allocate time for tasks that not have been made. |

#####Conservation issues:<br>

| #        |           Details                |   
|----------|---------------------------------------|
|    1     | Division of labor and cooperation - each task was divided into<br> different team member (or group) while coordinating the work<br> conventions. | 
|    2     | Meeting deadlines - we followed the task board we have done<br> and stood tasks. | 
|    3     |  Control and monitoring - improving code, and update points that<br> come up during work.| 

#####Challenges and Coping:<br>

| #        |           Details                 |   
|----------|---------------------------------------|
|    1     |Learning a new language Python (limited time). | 
|    2     | Understanding new system capabilities - App Engine and using it. | 
|    3     | **Challenges code** -<br>1. Implement Groups page using Many-to-many connections<br>2. Send link via E-mail:  We discovered writing code that only<br> the administrator can send a link to an email address (or someone with<br> administrator permissions).<br>3. Data Store - interfacing with the DB and work with him.| 
|    4     | Team-work the first time we worked as a team, we had to learn how to work together.  |

#####Risks
- Bad use of the site - Sending spam (therefore you can send a single man-Link single contact at a time)
- Not to be on time - could lead to the delay.
- We dealt with the outbreak of a database so we moved to md5

#####Guest Lecture
Guest reached introduced us to the world of start-ups, we realized the importance of the course and lessons learned: using GitHub, write commits.

#####Tools help
- **GitHub** - project management revolved around working with the GitHub.
<br>***wiki page:*** it has details of all the project stages, with relevant documents, code snippets and link to.
<br>***Giiter- GitHub chat*** - online availability of lecturers and members of the project.<br>
- **HuBoard** - board Project management tasks are managed in accordance rounds.<br>
- **Debug F12** - Working with the debugger helps and improves the code.<br>
- **App Engine** - Custom project in app-engine provides many features.<br>
- **Lectures, exercises and labs** - assisted learning topics relevant to the project.<br>
<br>(Creating a login, creating groups, commands and working with GitHub, SRS, SDS)

#####Development Process
- Raising the idea - Suggestion for a project.<br>
- Presenting the idea front of an audience (Couples)<br>
- Connecting with Work2Day- and selecting the idea ShareLink.<br>
- Management Code in GITHUB<br>
- Open board Tasks<br>
- Creating SRS, SDS, ZFR<br>
- Iter1 - Iter4<br>
- Project summary<br>

#####Work with client
At the end of Every round the customer see the progress of the project, given thought and focused us about these features that is interested in seeing.
The work was challenging, we learned need to be on time - and most importantly inform the client about changes that have not been agreed.

####F. General Comments
The course gave us new knowledge in: pre-project planning, writing papers,<br>
teamwork and the establishment of a project from concept to final product.<br>
In addition, we have gained more experience in development, and we were exposed<br>
to the tools currently accepted before the establishment of a project.<br> 
The course is very important.