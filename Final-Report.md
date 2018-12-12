## Abstract
The Service Express Android application allows Service Express engineers to easily look up equipment information. It allows users to scan serial numbers from barcodes via images from the camera or gallery and then look up those serial numbers in the Service Express database. The database will return information to the application such as equipment information, tickets, services documents, and more.

## Introduction
Service Express engineers used to use multiple excel spreadsheets and web apps when out servicing, supporting, or auditing at a customers site. They really needed one app that could replace all the other tools they were using. The Android native app we built in Kotlin for them does just that. The main screen of the application is a scanner that allows the engineers to take a picture, upload a picture, or manually enter a barcode serial number. Based on that serial number alone the app pulls the equipment info, job aids, service documents, and ticket history from the Service Express REST API and database and displays it to the engineer.

The mobile app also allows them to have all the auditing info in the same place. Engineers that are signed into the app will see which audits they currently have active and will allow them to record if they found the equipment on site and any notes while performing the audit. With this app, Service Express engineers will only need to take their mobile phone or tablet on-site with them and can work more efficiently. 

## Service Express Application:
TODO: Talk about app as a whole, how we used Firebase ML kit for scanner. How all info to populate screens is pulled from SEI backend they managed. 

### Scanner
| ![Scanner](https://i.imgur.com/eb16X2X.png) |
|:---:|
|Figure 1: Scanner Screen |

The scanner screen serves the purpose of scanning a barcode and retrieving data on the serial number found/entered. There are three ways to get a scan, manually entering the serial number, using the camera button, and using a photo on the phone with a barcode in it.

Manually entering the serial number: If a barcode cannot be read it is possible to manually enter the serial number into the serial number box directly. After a valid barcode is entered into the box, press the ‘search’ button to begin. If the serial number is not found a message stating that “Equipment not found” will be displayed, if the serial number is found, the Knowledge screen will be loaded.

Using the camera button: Pressing the camera button will open the phone’s camera, allowing the user to take a picture of a barcode. When a picture is taken the user is presented with two options, accept and redo. Redo allows for another picture to be taken, while accept will submit the picture and try to find a barcode in it. If one is found and the serial number found, the Knowledge screen will be loaded. Otherwise an error message will be displayed instead.

Using a photo from the phone’s gallery: Pressing the gallery button will open up a menu for the user to select a picture from their phone, when one is selected and submitted, a barcode will try to be read. If a barcode is found and the serial number is found, the Knowledge screen will be loaded. Otherwise an error message will be displayed instead.


### Knowledge Base Screen
| ![Knowledge Base Screen - Info](https://i.imgur.com/yDsf1ex.png) | ![Knowledge Base Screen - Job Aids](https://i.imgur.com/aE6JlDA.png) |
|:---:|:---:|
|Figure 2: Knowledge Base Screen - Information Tab|Figure 3: Knowledge Base Screen - Job Aids Tab|

The purpose of this screen is to give all details on a particular piece of equipment. Getting to this page requires a successful entry of a serial number from the Scanner Screen. There is a navigation bar that is navigable by tapping the individual items in the bar, or by swiping left/right. Above the navigation bar is a little bit of information about the piece of equipment. This is the name of the piece of equipment, a picture (if found), as well as if it is currently on contract. The Knowledge Base Screen is broken up into various tabs as follows:

#### Information
Displayed on this screen is a information attached to the piece of equipment. Displayed is the items manufacturer, category, type, model number, and platform family.

#### Job Aids
Displayed on this screen is a list of job aids attached to the piece of equipment. Each job aid is broken down into model, file name, and created date. The model and created date will display the model number and created date of the job aid attached to the piece of equipment. The file name will contain a link to download the file to the user’s phone if tapped.

#### Service Documents
Displayed on this screen is a list of service documents attached to the piece of equipment. Tapping on any of the documents will download them to the user’s phone.

#### Notes
Displayed on this screen is any notes attached to the piece of equipment. The display is broken up into four parts, agreement id, service notes, dispatch notes, and serial number.

#### Ticket History
Ticket History Base Screen
This screen displays a list of all the past service and support tickets associated with this piece of equipment. Each item in the list will show the ticket number, ticket type (service or support), ticket status, and the call date.

The ticket number field is a clickable link which will open up the ticket details when clicked. The detail page shown when clicked is dependent on the ticket type, either service or support.
Ticket History Details
This screen shows the specific details of a given ticket.  

The service detail screen is broken up into three main sections: Customer Information, Ticket Information, and Service Information.

The support detail screen is broken up into three main sections: Customer Information, Ticket Information, and Support Information.

### Audits
| ![Audits](https://i.imgur.com/J8yCznP.png) | ![Audits Detail](https://i.imgur.com/yZds57R.png) |
|:---:|:---:|
|Figure 4: Audits Base Screen|Figure 5: Audits Detail Screen|

#### Audit Base Screen
This screen has two portions, active audits, and recently closed audits. 

The active audits will display any audits currently active by the engineer currently logged in, as well as showing how many days (Call Age) the audit has been active. The ticket will appear in three different colors depending on how long it has been active, green if less than 10 days, yellow if it is between 10 days and 25 days, and red if above 25 days. The service ticket number can be selected to open up more details on the audit, the Audit Detail screen.

The recently closed audits shows the last 10 audits closed by the engineer currently logged in.


#### Audit Detail Screen
This screen displays the customer information as well as a list of equipment associated with the specific audit. 

Each item in the equipment list will show the equipment info, as well as a checkbox indicating the equipment was found and a section to enter audit notes for that given equipment. Each piece of equipment has their own submit button to send the audit info back to the database. 


## Software Engineering Code of Ethics and Professional Practice:

**1.01.** Accept full responsibility for their own work.

The three of us have been very up-front with the work we've split amongst each other during presentations and when filling out our journals, as well as giving Service Express the credit they deserve by setting up the Jira board, the REST API, and the database we were going to be using.

**3.11.** Ensure adequate documentation, including significant problems discovered and
solutions adopted, for any project on which they work.

All details of the app were included in the documentation we provided to Service Express.

**3.13.** Be careful to use only accurate data derived by ethical and lawful means, and use it
only in ways properly authorized.

All data in the app was provided to us through the REST API and database Service Express provided. All three developers signed an NDA at the beginning of the semester stating that we were not allowed to abuse the data we retrieved from Service Express.

**7.03.** Credit fully the work of others and refrain from taking undue credit.

The three of us have been very up-front with the work we've split amongst each other during presentations and when filling out our journals, as well as giving Service Express the credit they deserve by setting up the Jira board, the REST API, and the database we were going to be using.

**7.04.** Review the work of others in an objective, candid, and properly‐documented way.

Every story point was peer-reviewed by the other two developers before being merged into the working developer branch, at the end of a sprint Service Express would peer-review the code of the entire sprint one final time before merging into the master branch.

**8.02.** Improve their ability to create safe, reliable, and useful quality software at reasonable
cost and within a reasonable time.

The sprints we worked on were weekly, which meant every story point had to be completed within that week - we only ever let one story point get pushed back a week every other issue was completed on time.

**8.03.** Improve their ability to produce accurate, informative, and well‐written
documentation.

Service Express requested full documentation of the application at the end of the project, we as a team worked on it to produce a brief technical document explaining how the application works.

**8.04.** Improve their understanding of the software and related documents on which they
work and of the environment in which they will be used.

## Teamwork Reflection
TODO: Reflect on your experiences working on a team. How have you grown as professionals in your ability to work on a team? This section may have individual subsections for each team member.

Overall we worked very well as a team. Initially, Josh and Cameron, albeit in Java Android rather than Kotlin, had more mobile development experience than Dylan, but all were willing to learn! Tasks were assigned on a weekly basis solely based on the tasks for the sprint. If someone didn't know how to perform one of the tasks that person would typically assign that task to themselves and tried to get it to work. This means that by the end of the project no one person was responsible for one major part of the application, all three of us created/designed screens, created recycler views and populated them from a JSON, made POST and GET calls to the REST API, fixed bugs, etc. This worked out well for us as we all wanted as much experience with the app as possible, which worked out very well for all of us.

## Areas of Technical Growth
### Cameron
Prior to this experience, I had never worked with agile development or Kotlin but had worked with mobile development on multiple android apps. A lot of time on this project was learning how to convert my outdated Java Android knowledge to Kotlin, which means I spend many hours on forums learning the differences. The lack of experience with agile development turned out to be not as big of a deal as initially thought, my two more-experienced partners were very helpful as were our contacts over at Service Express.

Because of this experience, I am much more ready for the real world with more projects. I learned that constant communication makes for a great project and a great atmosphere internally between us developers and between Service Express. Having to learn proper Git for a project this large has also prepared me for the future as what we had to do during this project will be how I use Git professionally, rather than the small samples we learn about in class.


### Dylan
This project was a great learning experience for me. I got to learn so much about mobile development and had very supportive teammates that helped me along the way if I needed it. It was great to learn and work in Kotlin and I think its a valuable skill to add to my toolbox. I also learned a lot about integrating an API and parsing JSON objects, which I know will be useful in the future. 

Working so close with Service Express has also been great. From weekly remote sprint planning and reviews, to a few times on-site meetings with the stakeholders, I feel like I really got a glimpse into the industry world before diving into my career. The constant communication between SEI and my fellow teammates really paid off with a smooth development process. Although it may have spoiled me, I sure know what to look for as I start my career. 


### Josh
A lot of the technical growth that I experienced with this project was learning the Kotlin language and experiencing one week sprints. Everything else that I did with this project I already had experience with through an existing work environment or through teaching myself. Overall however, it was a great way to learn how to manage a project like this under smaller time constraints.

## Conclusions
TODO: A bit more here?

REMOVE THIS PARAGRAPH: State here an objective assessment of lessons learned, major difficulties encountered, things you wish you had done differently, and any opportunities you see for further work to enhance and/or extend your system. What specific knowledge and/or disciplines/methodologies, etc. were key to the team’s success? E.g., scrums, project management software, the frequency of meetings, a shared vision, version control, etc. What do you wish you would have known (either technical or soft skills) before tackling a project of this size and scope? In other words, how could the CS curriculum better prepare you for the capstone? What should you have paid more attention to?

All in all, it was a great project. We all learned many new skills and got great real world experience. We did not face too many difficulties a long the way, mostly just minor bugs. That was mainly due to SEI providing impeccable project management and constant communication. We do not plan to continue work on this project since it is property of SEI, but they have expressed interest in building on it, adding new features and rolling it out to their internal team.
