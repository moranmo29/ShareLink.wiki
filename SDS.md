#Software Design Specification
_________________________________________________________________________________________________
###[SDS](https://www.dropbox.com/s/ippzbgu17h7sukw/SDS.docx?dl=0)-in hebrew **--UPDATED--**
_________________________________________________________________________________________________
###1. Main page
This document will be organized patterns of system architecture:
Services external - taking information and secondary access.
Distribution departments - bulit simple relationships as possible between departments.
and connection between the different layers (database, logic, users, interface gui).

The goal is: to save coding cumbersome, planning how system behavior to be neatly and efficiently, realizing preparation clearly code.

Emphasis on the developments you should think about in advance, before writing the code itself.

This document three types of diagrams:

Deployment Diagrams
Deployment diagram is a diagram that describes the hardware with software components that sit on them.

Classes Diagrams
This department diagram describes the structure of the system by showing its departments, their properties and relationships between departments.
This category has crc cards diagram describing the departments and responsibilities, followed by a diagram showing the connections between them.
 
Sequence Diagrams
Sequence diagram is intended to describe the process and explain how the system and its components perform this process. This specification has two sequence diagrams for the two main conditions that exist in the project

In addition, the specification describes how to save the information and the types of files that the system will store(Persistence).

At the end of the specification set out functionality demands, and then there is a grid covering the risks
That may arise during the project: the severity of the impact on the project, the likelihood that the risk will occur, measures
Lowering risk and dealing if the risk occurs.

#####capability
![](https://www.imageupload.co.uk/images/2015/05/04/b731240cdf24b759.jpg)

###2.Deployment Diagrams
![Deployment Diagrams](https://www.imageupload.co.uk/images/2015/04/21/1.png)

**Application server**- our web
<br>
**Pc**- the user computer
<br>
**Google accounts**- google accounts from google server
<br>


This diagram shows that the use of database - google database, which will be stored in all the relevant details of the website.
The application contains the user interface, logical class and a link to the database above.
About not functional requirement of importing contacts from Google would like to receive information from google account.


###3.CRC Cards & Class/Object

CRC cards

![CRC cards](https://www.imageupload.co.uk/images/2015/04/21/2b790b.png)

The relationships between classes

![](https://www.imageupload.co.uk/images/2015/04/21/4d31d35ad9656712.png)

This diagram shows the tabs that reflect the first departments to be on the site.
Content tab shows the area of responsibility of the Department.


###4.Sequence Diagrams
 1.save link in my personal page

![](https://www.imageupload.co.uk/images/2015/04/21/4.png)

Steps:<br>
1. Login to the site - the user login (login)<br>
2. The user requires the system to maintain a link for it.<br>
3. Class link - the link receives and transfers it to the database where it is kept in the database <br>
4. Operation Save link in the right place.<br>
5. The database returns a success message.<br>
6. Department of link adds the new link at the top of the list.<br>
7. The user can see the new link at the top of the list.<br>


 2.send link to other users

![](https://www.imageupload.co.uk/images/2015/04/21/5.png)

Steps:<br>
1. Login to the site - the user login (login)<br>
2. The user requires the system to send a link to another user.<br>
3. Department of logic - the link receives and transfers it to the recipient.<br>
4. The user department recipient - putting the link to the list of links obtained.<br>
5. The user department recipient returns a success.<br>
6. Department of logic returns to the user a Blink Department sent destination.<br>
7. The user sees a message sending.<br>


###5.Persistence
<br>
![](https://www.imageupload.co.uk/images/2015/04/21/8.png)

<br>
This diagram describes the method of recording information and the types of files that the system will store in the database

####6.Non-functional requirements
A. Execution enviornment: python- google app engine, css and html files.<br>
B. Security: every user can watch only in his personal page, and the relevant his database.<br>
C. Compatibility: internet applications from any browser. <br>
D. Performance: simple interface with high performances. <br>


###7.Risk management
<br>
1-high , 3-low <br>
![](https://www.imageupload.co.uk/images/2015/04/21/adiiiiii.png)

###8.Product-documentation
On the main page we can send email (in the appropriate location) link, without registration,
Will be able to sign in or register an existing system filled with username, full name, email and password,
After login / register will be redirected to your personal page, where you can:
- Maintain links by copying the link address, adding a description if necessary, and clicking on the addition.
- View your contacts, and the option to add a new contact using the button adding, or deleting an existing contact.
- Send Link by selecting a contact from your list, copy the link address to the space, adding a description if needed and click "Send".
- Viewing a group you are in them, and the ability to open your own team, as well as the option to send a link to the group so that you get all the members of this group.

####9.[User Manual](https://github.com/moranmo29/ShareLink/wiki/User-Manual)

####10.[Developer Guide](https://github.com/moranmo29/ShareLink/wiki/developer-guide)

_____________________________________________________________________________________________________________