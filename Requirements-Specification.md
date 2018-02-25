#### US 01.01.01<br />As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested.
##### Use case 01.01.01: Add Task to Task List
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | User adds new task | 
| **Trigger** | User chooses add task option | 
| **PreCondition** | User has task to add | 
| **PostCondition** | Task successfully added | 
| **Flow** | 1. User is on List of Tasks screen<br />2. User selects button to add new task<br />3. System diplays title, description, location, and photos fields for editing<br />4. User selects field to edit<br />5. System supplies input method<br />6. User inputs information<br />7. When fields filled out user chooses add<br />8. System updates database with new task entry for User | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 01.02.01<br />As a task requester, I want to view a list of my tasks, with their titles and statuses.
##### Use case 01.02.01: View List Task Status
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User  | 
| **Goal** | User views list of tasks with the status of that task | 
| **Trigger** | User chooses the add task option | 
| **PreCondition** | User has tasks | 
| **PostCondition** | User is able to view list of tasks and status | 
| **Flow** | 1. User is on Main/Home screen<br />2. User chooses View All My Requested Tasks option<br />3. System displays list of users tasks with titles and status on My Requested Tasks page<br /> | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 01.03.01<br />As a task requester, I want to edit the details for any one of my tasks.
##### Use case 01.03.01: Edit Task Details
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | Edit the details of a task | 
| **Trigger** | User selects "edit" option | 
| **PreCondition** | User has task(s) added under their account | 
| **PostCondition** | Task is edited | 
| **Flow** | 1. User is viewing a task on View Task screen<br />2. User selects Edit Task option<br />3. System displays task's current properties in editable fields on Modify Task Screen<br />4. User chooses fields to edit<br />5. When desired information is entered user selects 'save' option<br />6. System updates task information in database | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 01.04.01<br />As a task requester, I want to delete a task of mine.
##### Use case 01.04.01: Delete Task
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | Delete a task | 
| **Trigger** | User selects "delete" option | 
| **PreCondition** | User has task(s) added under their account | 
| **PostCondition** | Task is deleted | 
| **Flow** | 1. User is viewing a task on View Task screen<br />2. User chooses delete task option<br />3. System prompts for confirmation of deletion<br />4. User selects confirmation option<br />5. System deletes task from database | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 02.01.01<br />As a task requester or provider, I want to view all the details for a given task, including its title, description, status, and lowest bid so far (if any).
##### Use case 02.01.01: View Selected Task Details
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User | 
| **Goal** | User is able to see task details (title, description, status, lowest bid) | 
| **Trigger** | User selects the task | 
| **PreCondition** | List of tasks is displayed | 
| **PostCondition** | Task details displayed | 
| **Flow** | 1. User is on List of Tasks screen<br />2. User clicks a task<br />3. System retrieves task information from database<br />4. Task details are displayed to user | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 02.02.01<br />As a task requester or provider, I want a task to have a status to be one of: requested, bidded, assigned, or done.
##### Use case 02.02.01: View Task Status
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User | 
| **Goal** | Task has status {requested, bidded, assigned or done} | 
| **Trigger** | User selects task | 
| **PreCondition** | List of tasks displayed | 
| **PostCondition** | Task status is displayed | 
| **Flow** | 1. User is on List of Tasks screen<br />2. User selects task<br />3. System retrieves task status from database<br />4. The status of the task is shown to the user | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 03.01.01<br />As a user, I want a profile with a unique username and my contact information.
##### Use case 03.01.01: Create Account
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User | 
| **Goal** | Create account for user | 
| **Trigger** | User selects "create account" option | 
| **PreCondition** | User must be in at login screen | 
| **PostCondition** | User has a newly created account | 
| **Flow** | 1. User is on initial Log in screen <br />2. User selects "New User? Register Here" option<br />3. User enters a unique username<br />4. User enters an email address<br />5. User enters valid phone number<br />6. User selects "create account" option<br />7. System validates account information (checks for username/email address already in use in database)<br />8a. If create account is successful, System updates database with new user and User is taken back to Log in screen<br />8b. If create account is unsuccessful, User is given error message indicating field to change | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 03.02.01<br />As a user, I want to edit the contact information in my profile
##### Use case 03.02.01: Edit Contact Information
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User | 
| **Goal** | User's contact information is changed | 
| **Trigger** | User presses "edit profile" button | 
| **PreCondition** | Edit profile button is shown | 
| **PostCondition** | User edits contact information | 
| **Flow** | 1. User is on User Profile screen<br />2. User selects the "edit profile" option<br />3. User is taken to screen where they can edit contact information<br />4. User edits fields<br />5. User selects "Update Info" option<br />6. System updates user information in database <br />7. User is taken back to User Profile screen with updated information | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 03.03.01<br />As a user, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.
##### Use case 03.03.01: Show User Name
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User | 
| **Goal** | Display any user's contact information  | 
| **Trigger** | select username | 
| **PreCondition** | a username is shown | 
| **PostCondition** | (other) user information is displayed to user | 
| **Flow** | 1. User is on any screen where a username is displayed<br />2. User selects username<br />3. System retrieves user information from database<br />4. User is taken to User Profile page<br />5. User is able to view the information of the profile<br />6. User selects the "Back" option and is taken back to the previous screen | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 04.01.01 (revised 2018-02-25)<br />As a task provider, I want to specify a set of keywords, and search for all tasks, with status: requested or bidded, whose description contains all the keywords.
##### Use case 04.01.01: Search By Keyword
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (provider) | 
| **Goal** | Find a task to bid on | 
| **Trigger** | Select search option/bar | 
| **PreCondition** | Have keywords to search for | 
| **PostCondition** | The set of results is retrived | 
| **Flow** | 1. User is on Main/Home screen<br />2. User selects "search for a task" option<br />3. User is brought to List of Tasks page with search bar at top<br />4. User selects the search bar<br />5. User enters a set of keywords into the search bar <br />6. Database is searched for tasks that contain the entered keywords<br /> 7. System retrieves tasks with keywords in title or description<br />8. Results displayed on List of Tasks page<br /> | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 04.02.01 (revised 2018-02-25)<br />As a task provider, I want search results to show each task with its task requester username, title, status, lowest bid so far (if any).
##### Use case 04.02.01: Display Search Results
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (provider) | 
| **Goal** | User sees search results | 
| **Trigger** | Search items returned | 
| **PreCondition** | 04.01.01 acheived | 
| **PostCondition** | Search results displayed to user with each task's task requester username, title, status, and lowest bid so far (if any) | 
| **Flow** | 1. Task provider is viewing Search Results screen <br />2. As 04.01.01 has been achieved, tasks from the search are displayed <br />3. For each search result, the task requester username, title, status and lowest bid so far are displayed | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 05.01.01<br />As a task provider, I want to make a bid on a given task with status: requested or bidded, using a monetary amount.
##### Use case 05.01.01: Make a Bid
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (provider) | 
| **Goal** | User makes a bid on a task | 
| **Trigger** | User selects "Make Bid" option in task description | 
| **PreCondition** | Task is selected and has status: requested or bidded | 
| **PostCondition** | Users bid is placed on task, task status set to bidded | 
| **Flow** | 1. Task provider is viewing List of Tasks screen<br />2. Task details shown to provider<br />3. If status is requested or bidded, user selects "make bid" option<br />4. User prompted to enter monetary amount<br />5. User confirms bid<br />6. System adds bid information to database | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 05.02.01 (revised 2018-02-14)<br />As a task provider, I want to view a list of tasks that I have bidded on, each with its task requester username, title, status, lowest bid so far, and my bid.
##### Use case 05.02.01: View Task User Bidded On
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (provider) | 
| **Goal** | User sees tasks they've bidded on | 
| **Trigger** | User selects view my bids option | 
| **PreCondition** | The user must have bid on the task | 
| **PostCondition** | Display tasks the user has bid on | 
| **Flow** | 1. User is on Main/Home screen<br />2. User selects "View my Bidded Tasks" option<br />3. System retrieves tasks that user has bids on from database<br />4. App displays list of tasks that user has bidded on with specified details, shown on Your Bidded Tasks page | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 05.03.01<br />As a task requester, I want to be notified of a bid on my tasks.
##### Use case 05.03.01: Notify of bid
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | System | 
| **Goal** | Send notification to requester | 
| **Trigger** | A bid is made on a task | 
| **PreCondition** | A bid has been made | 
| **PostCondition** | Notification sent to task requester | 
| **Flow** | 1. Task provider places bid on task<br />2. Bid added to list of bids on task<br />3. Notification of new bid on task sent to task requester | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 05.04.01<br />As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids.
##### Use case 05.04.01: View bidded tasks
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | User views own tasks that with status: bidded | 
| **Trigger** | User selects "Tasks bidded on" button | 
| **PreCondition** | User has tasks that have been bidded on | 
| **PostCondition** | User sees list of own tasks that have been bidded on | 
| **Flow** | 1. User is on Main/Home screen<br />2. User selects "tasks bidded on" option<br />3. System retrieves users tasks with status: bidded from database<br />4. User sees list of of own tasks with status: bidded on Your Requested Tasks with Bids page | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 05.05.01<br />As a task requester, I want to view the bids on one of my tasks.
##### Use case 05.05.01: View Task Bids
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requestor) | 
| **Goal** | User sees list of bids on selected task | 
| **Trigger** | User selects task from list of tasks | 
| **PreCondition** | List of tasks displayed | 
| **PostCondition** | List of bids on selected task displayed | 
| **Flow** | 1. All steps from use case 05.04.01. User sees Your Requested Tasks with Bids page, shown with list of own tasks with status: bidded<br />2. User selects task from list<br />3. User is brought to View Task screen and shown task details<br />4. User selects "view bids" option<br />5. System retrieves bids on task from database<br />6. List of bids for task are shown on Bids screen | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 05.06.01<br />As a task requester, I want to accept a bid on one of my tasks, setting its status to assigned, and clearing any other bids on that task.
##### Use case 05.06.01: Accept Bid
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | Accept a bid on my task | 
| **Trigger** | User selects 'accept bid' option | 
| **PreCondition** | My task with a bid I want to accept | 
| **PostCondition** | Bid accepted, winning bidder notified, all other bids cleared | 
| **Flow** | 1. All steps from use case 05.05.01. User sees Bids page, shown with list of bids for their selected task<br />2. System supplies user with list of providers who have placed bids on a task<br />3. Requester selects one of the bids<br />4. System prompts to accept bid<br />5. User confirms<br />6. System changes task status to assigned<br />7. System clears all other bids<br />8. System notifies provider that their bid was accepted<br /> | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 05.07.01<br />As a task requester, I want to decline a bid on one of my tasks.
##### Use case 05.07.01: Decline Bid
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requestor) | 
| **Goal** | Decline a bid on my task | 
| **Trigger** | User selects decline option | 
| **PreCondition** | User has task with bid they want to decline | 
| **PostCondition** | Bid is declined | 
| **Flow** | 1. All steps from use case 05.05.01. User sees Bids page, shown with list of bids for their selected task<br />2. User selects bid from list<br />3. User prompted to accept or decline bid<br />4. User selects decline<br />5. System removes bid on task from database<br />6. Bid removed from task | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 06.01.01<br />As a task provider, I want to view a list of tasks I am assigned, each task with its task requester username, title, status, and my accepted bid.
##### Use case 06.01.01: View List of Tasks
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (provider) | 
| **Goal** | View list of tasks user is assigned to with username title and status | 
| **Trigger** | View list option | 
| **PreCondition** | None | 
| **PostCondition** | Lists tasks available to user | 
| **Flow** | 1. User is on Main/Home screen<br />2. User selects "view assigned tasks" option<br />3. System retrieves tasks that have status assigned and where user is provider<br />4. User sees list of assigned tasks with specified details on Your Assigned Tasks page | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 06.02.01<br />As a task requester, I want to view a list of my tasks with status: assigned, each task with its task provider username, title, status, and accepted bid
##### Use case 06.02.01: View Tasks Assigned
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | User can see list of assigned tasks with details | 
| **Trigger** | User selects "view list" option | 
| **PreCondition** | User has assigned tasks | 
| **PostCondition** | List of assigned tasks displayed | 
| **Flow** | 1. User is on Main/Home screen<br />2. User selects View My In-Progress Tasks to view list of assigned tasks<br />3. System retrieves users tasks with status assigned<br />4. System displays list of assigned tasks along with relevant information on Your In-Progress Tasks page | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 07.01.01<br />As a task requester, I want to set a task with status: assigned to have status: done, when it is completed.
##### Use case 07.01.01: Task done status
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | User sets task as done when completed | 
| **Trigger** | User selects option to set task to complete | 
| **PreCondition** | User selects task they want to update | 
| **PostCondition** | On success, task status is updated to 'done' | 
| **Flow** | 1. User is on View Task screen for task<br />2. User selects Edit Task option<br />3. User is brought to Modify Task screen<br />4. User selects option to update status<br />5. System supplies list of valid status changes<br />6. User selects done option<br />7. System prompts for confirmation<br />8. User confirms<br />9. System updates status in database<br /> | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 07.02.01<br />As a task requester, I want to set a task with status: assigned to have status: requested, when it is not completed.
##### Use case 07.02.01: Set Task Status Requested
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requested) | 
| **Goal** | User sets status of task from assigned to requested | 
| **Trigger** | User selects option to set task status | 
| **PreCondition** | User selects task to update | 
| **PostCondition** | Task status set to requested | 
| **Flow** | 1. Same as steps 1-5 from use case 07.01.01<br />2. Requester changes status from assigned to requested<br />3. same as steps 7-9 from use case 07.01.01 | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 09.01.01<br />As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine.
##### Use case 09.01.01: Add Photo to Task
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | Add image associated with selected task | 
| **Trigger** | Select add image option | 
| **PreCondition** | Must be adding or editing a selected task. Image must be under 65536 bytes | 
| **PostCondition** | Image succesfully added to task | 
| **Flow** | 1. User is on Add/Edit Task Screen<br />2. User selects add image option<br />3. User takes photo or browses photo gallery on device<br />4. User uploads chosen photo(s)<br />5. System adds photos to task information in database<br />5. Photos appear when the user selects View Photos from the View Task page | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 09.02.01<br />As a task requester or provider, I want to view any attached photograph for a task
##### Use case 09.02.01: View Task Images
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User | 
| **Goal** | User can view attached photograph(s) for a task | 
| **Trigger** | User selects "view images" option | 
| **PreCondition** | User viewing a task | 
| **PostCondition** | Task photos shown to user | 
| **Flow** | 1. User is on View Task screen for a task<br />2. If there are photos attached to a task, User selects thumbnail<br />3. System shows enlarged version of photo attached to task to user | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 10.01.01<br />As a task requester, I want to specify a geo location on a map as further viewable details to a task of mine.<br />
##### Use case 10.01.01: Add Location
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requestor) | 
| **Goal** | Add geographic location as a viewable detail | 
| **Trigger** | User selects add location option | 
| **PreCondition** | User has a task and a desired location | 
| **PostCondition** | Location added to task | 
| **Flow** | 1. User is on Add/Edit Task screen<br />2. User selects Add/Edit Location button.<br /> 3. Modify Location page is displayed <br /> 4. User selects location from a map<br /> 5. User presses the confirm button<br />6. System adds location information to task details in database<br />7. Location information is shown in task details | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 10.02.01<br />As a task requester or provider, I want to view any geo location for a task, on a map
##### Use case 10.02.01: View Location
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User | 
| **Goal** | See a tasks location on map | 
| **Trigger** | User selects view map option | 
| **PreCondition** | User viewing task with a location | 
| **PostCondition** | User sees location on map | 
| **Flow** | 1. User is on View Task screen for a task<br />2. User selects "view geo-location" option<br />3. System retrieves location information for task from database<br />4. System shows geo-location for task on Map page | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 10.03.01<br />As a task provider, I want to see a map of all tasks (that have locations), with status: requested or bidded, that are within 5 km of my current location.
##### Use case 10.03.01: Map Of All Tasks
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (provider) | 
| **Goal** | User sees requested/bidded tasks within 5km of their location | 
| **Trigger** | User selects "map of all tasks" option | 
| **PreCondition** | Tasks within 5 km with status: requested/bidded exist | 
| **PostCondition** | Map of all tasks displayed to user | 
| **Flow** | 1. User is on Main/Home screen<br />2. User selects "view map of all tasks" option<br />3. System retrieves location of user<br />4. System retrieves tasks within 5 km of location with status: requested/bidded from database<br />5. Map with tasks is shown to user on Maps screen | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 11.01.01<br />As a requestor or provider, I would like to see a rating of the user I will accept work from or provide work for respectively.
##### Use case 11.01.01: View Rating
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User | 
| **Goal** | User sees any user's rating. | 
| **Trigger** |  | 
| **PreCondition** | User is viewing a user profile. | 
| **PostCondition** | User sees a rating. | 
| **Flow** | 1. User is on screen with provider or requesters username displayed<br />2. User selects username<br />3. System retrieves user information from database<br />4. User views User Profile page of requestor or provider<br />5. Average rating of user shown in profile | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 11.02.01 As a requestor or provider, I would like to give a rating to the user who completed my task or to the user whose task I completed respectively
##### Use case 11.02.01: Give Rating
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User sees requested/bidded tasks within 5km of their location | 
| **Goal** | User gives other user a rating out of 5 | 
| **Trigger** | User selects "give rating" option | 
| **PreCondition** | User sets task status: done | 
| **PostCondition** | Rating given to user | 
| **Flow** | 1. Requester sets task status to done on Modify Task screen<br />2. System prompts users (requester and provider) to give rating out of 5<br />3. User sets rating for other user out of 5<br />4. Rating for task is saved and average rating is updated in database by the system | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases