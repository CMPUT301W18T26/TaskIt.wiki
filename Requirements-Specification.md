#### US 01.01.01<br />As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested.
##### Use case 01.01.01: Add Task to Task List
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | User adds new task | 
| **Trigger** | User chooses add task option | 
| **PreCondition** | User has task to add | 
| **PostCondition** | Task successfully added | 
| **Flow** |  | 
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
| **Flow** |  | 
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
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 01.04.01<br />As a task requester, I want to delete a task of mine.
##### Use case 01.04.01: Edit Task Details
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | Delete a task | 
| **Trigger** | User selects "delete" option | 
| **PreCondition** | User has task(s) added under their account | 
| **PostCondition** | Task is deleted | 
| **Flow** |  | 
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
| **Flow** |  | 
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
| **Flow** |  | 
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
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 03.02.01<br />As a user, I want to edit the contact information in my profile
##### Use case Edit Contact Information: 03.02.01
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User | 
| **Goal** | User's contact information is changed | 
| **Trigger** | User presses "edit profile" button | 
| **PreCondition** | Edit profile button is shown | 
| **PostCondition** | User edits contact information | 
| **Flow** |  | 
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
| **Flow** |  | 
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
| **Flow** |  | 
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
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 05.01.01<br />As a task provider, I want to make a bid on a given task with status: requested or bidded, using a monetary amount.
##### Use case Make a Bid: 05.01.01
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (provider) | 
| **Goal** | User makes a bid on a task | 
| **Trigger** | User selects "Make Bid" option in task description | 
| **PreCondition** | Task is selected and has status: requested or bidded | 
| **PostCondition** | Users bid is placed on task, task status set to bidded | 
| **Flow** |  | 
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
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 05.03.01<br />As a task requester, I want to be notified of a bid on my tasks.
##### Use case Notify of bid: 05.03.01
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | System | 
| **Goal** | Send notification to requester | 
| **Trigger** | A bid is made on a task | 
| **PreCondition** | A bid has been made | 
| **PostCondition** | Notification sent to task requester | 
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 05.04.01<br />As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids.
##### Use case View bidded tasks: 05.01.01
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | User views own tasks that with status: bidded | 
| **Trigger** | User selects "Tasks bidded on" button | 
| **PreCondition** | User has tasks that have been bidded on | 
| **PostCondition** | User sees list of own tasks that have been bidded on | 
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

##### Use case 05.05.01: View Task Bids
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requestor) | 
| **Goal** | User sees list of bids on selected task | 
| **Trigger** | User selects task from list of tasks | 
| **PreCondition** | List of tasks displayed | 
| **PostCondition** | List of bids on selected task displayed | 
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 05.06.01<br />As a task requester, I want to accept a bid on one of my tasks, setting its status to assigned, and clearing any other bids on that task.
##### Use case Accept Bid: 05.06.01
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | Accept a bid on my task | 
| **Trigger** | User selects 'accept bid' option | 
| **PreCondition** | My task wityh a bid I want to accept | 
| **PostCondition** | Bid accepted | 
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

##### Use case 05.07.01: Decline Bid
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requestor) | 
| **Goal** | Decline a bid on my task | 
| **Trigger** | User selects decline option | 
| **PreCondition** | User has task with bid they want to decline | 
| **PostCondition** | Bid is declined | 
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 06.01.01<br />As a task provider, I want to view a list of tasks I am assigned, each task with its task requester username, title, status, and my accepted bid.
##### Use case View List of Tasks: 06.01.01
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (provider) | 
| **Goal** | View list of tasks user is assigned to with username title and status | 
| **Trigger** | View list option | 
| **PreCondition** | None | 
| **PostCondition** | Lists tasks available to user | 
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 06.02.01<br />As a task requester, I want to view a list of my tasks with status: assigned, each task with its task provider username, title, status, and accepted bid
##### Use case View Tasks Assigned: 06.02.01
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | User can see list of assigned tasks with details | 
| **Trigger** | User selects "view list" option | 
| **PreCondition** | User has assigned tasks | 
| **PostCondition** | List of assigned tasks displayed | 
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 07.01.01<br />As a task requester, I want to set a task with status: assigned to have status: done, when it is completed.
##### Use case Task done status: 07.01.01
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | User sets task as done when completed | 
| **Trigger** | User selects option to set task to complete | 
| **PreCondition** | User selects task they want to update | 
| **PostCondition** | On success, task status is updated to 'done' | 
| **Flow** |  | 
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
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 09.01.01<br />As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine.
##### Use case Add Photo to Task: 09.01.01
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (requester) | 
| **Goal** | Add image associated with selected task | 
| **Trigger** | Select add image option | 
| **PreCondition** | Must be adding or editing a selected task. Image must be under 65536 bytes | 
| **PostCondition** | Image succesfully added to task | 
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 09.02.01<br />As a task requester or provider, I want to view any attached photograph for a task
##### Use case View Task Images: 09.02.01
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User | 
| **Goal** | User can view attached photograph(s) for a task | 
| **Trigger** | User selects "view images" option | 
| **PreCondition** | User viewing a task | 
| **PostCondition** | Task photos shown to user | 
| **Flow** |  | 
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
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 10.02.01<br />As a task requester, I want to specify a geo location on a map as further viewable details to a task of mine.
##### Use case 10.02.01: View Location
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User | 
| **Goal** | See a tasks location on map | 
| **Trigger** | User selects view map option | 
| **PreCondition** | User viewing task with a location | 
| **PostCondition** | User sees location on map | 
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 10.03.01<br />As a task provider, I want to see a map of all tasks (that have locations), with status: requested or bidded, that are within 5 km of my current location.
##### Use case Map Of All Tasks: 10.03.01
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User (provider) | 
| **Goal** | User sees requested/bidded tasks within 5km of their location | 
| **Trigger** | User selects "map of all tasks" option | 
| **PreCondition** | Tasks within 5 km with status: requested/bidded exist | 
| **PostCondition** | Map of all tasks displayed to user | 
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 11.01.01<br />As a requestor or provider, I would like to see a rating of the user I will accept work from or provide work for respectively.
##### Use case View Rating: 11.01.01
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User | 
| **Goal** | User sees any user's rating. | 
| **Trigger** |  | 
| **PreCondition** | User is viewing a user profile. | 
| **PostCondition** | User sees a rating. | 
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 

#### US 11.02.01 As a requestor or provider, I would like to give a rating to the user who completed my task or to the user whose task I completed respectively
##### Use case Give Rating: 11.02.01
| Category | Description| 
| ---- | ---- | 
| **Participating Actors** | User sees requested/bidded tasks within 5km of their location | 
| **Goal** | User gives other user a rating out of 5 | 
| **Trigger** | User selects "give rating" option | 
| **PreCondition** | User sets task status: done | 
| **PostCondition** | Rating given to user | 
| **Flow** |  | 
| **Exceptions** |  | 
| **Includes** |  | 
| **Extends** |  | 
| **Related Artifacts** |  | 

##### Test Cases 
 
