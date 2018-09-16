## Languages
The two languages that we have to use for this project are Kotlin and XML. Kotlin is used for the logical components while XML is used to style the screen for Android applications.

## Frameworks, Libraries, and APIs
For libraries we are looking at using the machine learning kit from Firebase that is still currently in beta. This is because the old Android barcode scanning API was moved into this new API and we need barcode scanning. We are also going to be using Retrofit for our REST calls. Another library we may be using is called CameraKit. It's an open source library on GitHub that easily integrates camera usage into the application.

## Code Repository Organization
Our code is going to be stored on SEI's Bitbucket server and it will have the typical android studio project structure. The unique structure is going to come from our packages and kotlin files. An example structure we might have is shown below. We will be separating data models, activities (views), and the API interface into separate structures to try and keep a cleaner structure.
![Code Package Structure](https://i.imgur.com/W8P9MpW.png)

## Database Structure
Our database structure is going to be dependent on how SEI structures their API. We do not know this information as of the time of this study, but we will be working with SEI to ensure we can properly use their API.

## System Organization
The user will log into the Android application and then there we will multiple activities they can use. One activity will allow them to scan a barcode and then decide if they want to send the retrieved information to the SEI API to pull back information regarding the product they just scanned. Another activity will allow the user to manually type a serial number into a search box to retrieve information related to that serial number against the SEI API. There will also be the idea of an audit list to see the history of items scanned.
![Organization Chart](https://i.imgur.com/Wu5ocP3.png)

## Development 
All of this project will be developed on our local machines using Android Studio. The only external API we have to use is the one provided by SEI to access information regarding their equipment. All code will be stored on SEI's bitbucket server and managed using our choice of git user interface.

## Non-trivial Requirements

### Scanning Barcodes
We have to be able to use the phone's camera to scan barcodes and use that data to search for a product. Firebase has a machine learning kit with some startup code and a tutorial on how to get this running, we will be using this.

## Wireframes
Some examples of how the app will work with a REST API and barcode scanning are shown below. The first image shows the occurrences of a string on Wikipedia using their API. The second image shows the successful use of Firebase's barcode scanning API.

![Wikipedia API](https://i.imgur.com/2nu3B0R.jpg)
![Firebase barcode scanning API](https://i.imgur.com/Njm3V84.jpg)

## Division of Labor
Our project is being managed by SEI using Jira. There, they have created many issues in week long sprints. These short sprints mean only three or four issues are getting pulled into each one. This makes division of work easy. Given the issues for a sprint, we will evenly divide them into one issue per person based on the developers strengths and the issue requirements. As we finish an issue, we will take another one from the To-Do column in Jira. This will keep an even division of labor as one developer might finish two simple issues, and another only finish one harder issue. The ultimate goal is that everyone is working throughout the entire sprint. Pair programming if the lack of issues makes it necessary.

## Work Policies
As mentioned, we are using a Bitbucket repository managed by SEI. In that repository, we will be using the master branch as our production branch, which will hold the most polished product. Everyday development will include a branch per issue (following the label/issue-number-Issue-title convention) on our local machines, which will lead to a pull request into a branch called master-dev when stable and ready to test. Before approving the pull request into master-dev, we will peer review each others work. At the end of each sprint, we will create a pull request for master-dev into master. At this time, SEI will do a code review before approving the pull request into master. 

## Test Plan
We plan to use Unit tests for the internal functionality such as the API calls. We also plan to do automated integration testing using the Espresso framework to test our UI components of the app (if we have the time necessary to do so).

## Deliverables and Milestones
SEI has decided to run 1 week sprints for this shorter term project to maximize time and communication. They have also created the issues in Jira and put them into sprints. Below is how the SEI sprints will fit into the three sprint schedule for the course, as well as their issues. 

### Sprint 1

| **SEI Sprint** | **Issue**                               |
|----------------|-----------------------------------------|
| Sprint 1       | Research - Scanning types               |
|                | Access to Database                      |
|                | Setup work environment                  |
| Sprint 2       | Create/Design Login Page                |
|                | Research - Login Session                |
|                | Login Credentials                       |
|                | Display Login Errors                    |
| Sprint 3       | Design Landing Page                     |
|                | Create/Find Icons for each function     |
|                | Route buttons to navigate to each page  |


### Sprint 2

| **SEI Sprint** | **Issue**                                        |
|----------------|--------------------------------------------------|
| Sprint 4       | Manually type equipment                          |
|                | Scanning equipment                               |
|                | Return part not found                            |
| Sprint 5       | View last 15 pieces - history                    |
|                | Ability to add to current audit list             |
|                | Ability to select which open audit to add to     |
| Sprint 6       | Design knowledge base page                       |
|                | Information to display                           |
|                | Ability to add any part to audit list            |
| Sprint 7       | Button to open camera                            |
|                | Design/Display page for audit lists              |
|                | Ability to add any part to audit list            |
|                | Ability to delete audit list prior to submission |
|                | Required fields for submission                   |
|                | Show service notes                               |
|                | Error log                                        |


### Sprint 3
Currently SEI does not have anymore sprints.