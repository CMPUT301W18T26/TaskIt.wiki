#### US 01.01.01<br />As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested.
##### Use case 01.01.01: Add Task to Task List
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | User adds new task | 
| **Trigger** | User chooses add task option | 
| **PreCondition** | User has task to add | 
| **PostCondition** | Task successfully added | 
| **Flow** | 1. System diplays title, description, location, and photos fields for editing<br />2. User selects field to edit<br />3. System supplies input method<br />4. User inputs information<br />5. When fields filled out user chooses add | 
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
| **Flow** | 1. User chooses view my tasks option<br />2. System displays list of requested tasks<br /> | 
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
| **Flow** | 1. System displays task's current properties in editable fields<br />2. User chooses fields to edit<br />3. When desired information is entered user selects 'save' option<br />4. System stores new information | 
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
| **Flow** | 1. User chooses delete task option<br />2. System prompts for confirmation of deletion<br />3. User selects confirmation option<br />4. System deletes task | 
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
| **Flow** | 1. User clicks a task<br />2. Task details are displayed to user | 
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
| **Flow** | 1. User selects task<br />2. The status of the task is shown to the user | 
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
| **Flow** | 1. User selects "create account" option<br />2. User enters a unique username<br />3. User enters an email address<br />4. User enters valid phone number<br />5. User selects "create account" option<br />6. User is taken to main screen | 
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
| **Flow** | 1. User selects the "edit profile" option<br />2. User is taken to screen where they can edit contact information<br />3. User selects "done" option <br />4. User is taken back to main screen | 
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
| **Flow** | 1. User selects username<br />2. User is taken to user profile screen<br />3. User is able to view the information of the profile<br />4. User selects the "done" option and is taken back to the previous screen | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 04.01.01<br />As a task provider, I want to specify a set of keywords, and search for all tasks, with status: requested or bidded, whose description contains all the keywords.
##### Use case 04.01.01: Search By Keyword
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (provider) | 
| **Goal** | Find a task to bid on | 
| **Trigger** | Select search option/bar | 
| **PreCondition** | Have keywords to search for | 
| **PostCondition** | The set of results is retrived | 
| **Flow** | 1. User selects the search bar option<br />2. User enters a set of keywords into the search bar <br /> | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 04.02.01<br />As a task provider, I want search results to show each task with its task requester username, title, status, lowest bid so far (if any).
##### Use case 04.02.01: Display Search Results
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (provider) | 
| **Goal** | User sees search results | 
| **Trigger** | Search items returned | 
| **PreCondition** | 04.01.01 acheived | 
| **PostCondition** | Search results displayed to user | 
| **Flow** | 1. User selects the "enter" option to process the query<br />2. User is returned the tasks with the proper information that match the query | 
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
| **Flow** | 1. Task provider views list of tasks<br />2. Task details shown to provider<br />3. If status is requested or bidded, user selects "make bid" option<br />4. User prompted to enter monetary amount<br />5. Bid successfully placed on task | 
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
| **Flow** | 1. User selects "view my bids" option<br />2. App displays list of tasks that user has bidded on with specified details | 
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
| **Flow** | 1. User selects "tasks bidded on" option<br />2. User sees list of of own tasks with status: bidded | 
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
| **Flow** | 1. User selects task with status: bidded<br />2. List of bids for task are shown | 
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
| **PreCondition** | My task wityh a bid I want to accept | 
| **PostCondition** | Bid accepted, winning bidder notified, all other bids cleared | 
| **Flow** | 1. System supplies user with list of providers who have placed bids on a task<br />2. Requester selects one of the bids<br />3. System prompts to accept bid<br />4. User confirms<br />5. System changes task status changed to accepted<br />6. System clears all other bids<br />7. System notifies provider that their bid was accepted<br /> | 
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
| **Flow** | 1. User selects task with status: bidded<br />2. List of bids for task are shown<br />3. User selects bid from list<br />4. User prompted to accept or decline bid<br />5. User selects decline<br />6. Bid removed from task | 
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
| **Flow** | 1. User selects "view assigned tasks" option<br />2. User sees list of assigned tasks with specified details | 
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
| **Flow** | 1. User selects option to view list of assigned tasks<br />2. System displays list of assigned tasks along with relevant information | 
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
| **Flow** | 1. User selects option to update status<br />2. System supplies list of valid status changes<br />3. User selects done option<br />4. System prompts for confirmation<br />5. User confirms<br />6. System updates status<br /> | 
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
| **Flow** | 1. Provider does not complete task assigned to<br />2. Requester views task details<br />3. Requester selects "edit status"<br />4. Requester changes status from assigned to requested<br />5. Task status updated  | 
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
| **Flow** | 1. User adds new task or edits existing task<br />2. User selects add image option<br />3. User takes photo or browses photo gallery on device<br />4. User uploads chosen photo(s)<br />5. Photos appear in task details | 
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
| **Flow** | 1. User views details for a task<br />2. If there are photos attached to a task, User selects one<br />3. Photo attached to to task is shown to user | 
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
| **Flow** | 1. User adds new task or edits existing task <br />2. User enters information into location field of task <br />3. Location information is added to task details | 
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
| **Flow** | 1. User selects task from a list<br />2. User selects "view location" from task details<br />3. App shows geo location for task on a map | 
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
| **Flow** | 1. User selects "map of all tasks" option<br />2. App retrieves location of user<br />3. App searches for tasks within 5 km of location with status: requested/bidded<br />4. Map with tasks is shown to user | 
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
| **Flow** | 1. User views profile of requestor or provider<br />2. Average rating of user shown in profile | 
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
| **Flow** | 1. Requester sets task status to done<br />2. Application prompts user to give rating out of 5<br />3. User sets rating for other user out of 5<br />4. Rating for task is saved and average rating is updated | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 
