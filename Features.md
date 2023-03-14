# Features

### USE CASE  
![alt](https://i.imgur.com/sxuCJtc.png)

### USER STORIES

**1. SIGN-IN PAGE**

**US-001: SIGN-IN TO W2**

**Description:**
As a user, I want to have a sign-in function so that I can take further actions on W2

**Acceptance Criteria:**

**Scenario 1: Sign-in by inputting email and password**  
GIVEN I have  an email account that includes the NCC domain  
AND I am on the W2 portal  
WHEN I input my email address and password  
AND I choose the Sign-in option  
THEN I can login to the W2 successfully  
AND I am directed to the homepage  

**Scenario 2: Sign in with Google account**  
GIVEN I have an email account that includes the NCC domain  
AND I am on the W2 portal  
WHEN I choose the Sign-in with Google option  
AND I select my account  
THEN I can login to the W2 successfully  
AND I am directed to the homepage  

**2. HOMEPAGE**

**US-002: CREATE A SIDEBAR**

**Description:**
As a user, I want to have a sidebar which includes all functionalities so that I can find and access to them easier

**Acceptance Criteria:**

**Scenario 1: Default of the sidebar**  
GIVEN I sign-in to the portal successfully  
WHEN I am on the homepage  
THEN I can see all the functionality options are displayed on the sidebar, containing:  
* Home  
* My tasks  
* Works & Projects (includes WFH request sub-option)  
* Office (includes Change Office request sub-option)  
* Asset & Facility (includes Device request sub-option)  
* Arrow icon  

**Scenario 2: The sidebar can be collapsed**  
GIVEN the sidebar is displayed  
WHEN I click on the arrow button at the bottom of the sidebar  
THEN The sidebar will be collapsed  
AND All the options will be hidden  

**Scenario 3: The sidebar can be expanded**  
GIVEN The sidebar is collapsed  
WHEN I click on the arrow button at the bottom of the sidebar  
THEN The sidebar will be expanded  
AND All the options will be displayed on the sidebar  

**US-003: DIRECT TO A SPECIFIC PAGE**  

**Description:**   
As a user of W2, I want to go to a related page when I select a specific suggestion or a menu option on the sidebar so that I can take further action on that page  

Acceptance Criteria:  

**Scenario 1: Link suggestions to a specific page**  

GIVEN I am on the Homepage  
WHEN I click on a specific suggestion at the Homepage  
THEN That related page will be displayed  

**Scenario 2: Link menu option to a specific page**  
GIVEN I am on the Homepage  
WHEN I click on a specific option on the sidebar  
THEN That related page will be displayed


**3. MY TASK PAGE**  

**US-003: CREATE MY TASK PAGE**  

**Description:**  
As a user of W2, I want to access My task page so that I can view all tasks belonging to me.  

**Acceptance Criteria:**  
**Scenario:**  
GIVEN I am on the homepage  
WHEN I click on “My task” option on the sidebar  
THEN I will be directed to the “My task” page, containing:  
* Title: Task (top left corner)  
* Settings icon (top right corner)  
* All of my previous tasks will be displayed with these columns: Title, State, Status, Date & User  

**US-004: CREATE FILTER FUNCTION**  

**Description:**  
As a PM who manages my staff tasks, I want to have a filter function on the “My Tasks” page so that I can apply it to distinguish which request that I made with my staff’s ones.  

**Acceptance Criteria:**  

**Scenario 1: Default of filter option**  
GIVEN I am on the “My Tasks” page  
WHEN I click on the Settings icon   
THEN The “My Request” filter will displayed with a slide button  

**Scenario 2: Filter the task**  
GIVEN I am on the “My Tasks” page  
WHEN I click on the Settings icon   
AND I click on the slide button at “My requests”  
THEN All tasks that requested by me are shown on the page  


**4. WORK & PROJECT PAGE**  

**US-008: Default of Work & Project Page**  

**Description:**   
As a user of W2, I want to have a Work & Project Page which will contain the WFH request type only so that I will be able to send request and manage them easier  

**Acceptance Criteria:**  

**Scenario 1: Default of Work & Project Page**  

GIVEN I am on the homepage  
WHEN I clicks on “WFH” below the Work & Project option at the sidebar  
THEN A new page is displayed, containing:  
Title: Task (top left corner)  
Button: New task (top right corner)  
Icon: Settings (right side of “New task” button)  
Columns: Request, PM Approval, Customer Approval, Reject & Done  

**US-009: Create WFH Request modal**  

**Description:** 
As a user, I want to have the WFH Request modal at the Work & Project page so that I can fill all necessary information and send the request to my PM  

**Scenario 1: Default of WFH Request modal**  
GIVEN I am at the Work & Project page  
WHEN I click on “New Task” button  
THEN The “WFH request” popup is displayed, containing:  
* Title: “WFH  request” in the top middle  
* Icons: Close (top right corner)  
* Mandatory fields: Due date start & Due date end (includes date picker icon)  
* Textbox: Content  
* Button: Submit (bottom right corner)  

**Scenario 2: Submit request successfully**  
GIVEN The WFH request popup is opened  
WHEN I input information into mandatory fields  
AND I clicks on Submit button  
THEN That request is sent to my PM successfully  

**Scenario 3: Apply Date picker at Date field**  
GIVEN The “WFH request” popup is displayed  
WHEN I click on the calendar icon at Start/End Date field  
THEN Calendar is opened  
AND I can select the date from it  

**US-010: APPLY FILTER FUNCTION**  

**Description:** 
As a user of W2, I want to have a filter function on the WFH request page so that all tasks are filtered by options and I can follow them easier  

**Acceptance Criteria:**  

**Scenario 1: Default of filter options**  
GIVEN I am on the “My Tasks” page  
WHEN I click on the Settings icon   
THEN The filter options will displayed, containing:  
View by status (includes a slide button)  
My Request (includes a slide button)  

**Scenario 2: Filter by status**  
GIVEN I am on the “My Tasks” page  
WHEN I click on the Settings icon   
AND I click on the slide button at “View by Status”  
THEN All tasks are divided into columns, includes:  
* Doing  
* Approved  
* Rejected  

**Scenario 3: Filter by tasks**  
GIVEN I am on the “My Tasks” page  
WHEN I click on the Settings icon   
AND I click on the slide button at “My requests”  
THEN All tasks that requested by me are shown on the page  

**5. OFFICE PAGE**  

**US-011: Default of Office Page**  

**Description:**   
As a user of W2, I want to have a page which will contain the Change Office request type only so that I will be able to send request and manage them easier  

**Acceptance Criteria:**  

**Scenario 1: Default of Office Page**    
GIVEN I am on the homepage    
WHEN I clicks on “Office” option at the sidebar    
THEN The a new page is displayed, containing:  
* Title: Task (top left corner)  
* Button: New task (top right corner)  
* Icon: Settings (right side of “New task” button)  
* Columns: Request, Wait Approval, Current Office Approval, Destination Office Approval, Approved & Rejected  

**US-012: Create Change Office Request modal**  

**Description:**  
As a user, I want to have the Change Office Request modal at the Office page so that I can fill all necessary information and send the request to my PM when I need to work at another office.  

**Acceptance Criteria:**  

**Scenario 1: Default of the Change office request popup**  
GIVEN “Select a Type” popup is opened  
AND I selected “Change office request” option  
WHEN I click on “Next” button  
THEN The “Change office request” popup is displayed, containing:  
Title:  “Change office request” in the top middle  
Icons: Back (top left corner) & Close (top right corner)  
* Mandatory fields: Current Office, Destination Office, Date  
* Content textbox (optional)  
* Button: Submit (bottom right corner)  

**Scenario 2: Dropdown list at Current Office & Destination Office field**  
GIVEN The “Change office request” popup is displayed  
WHEN I click on the Current Office/ Destination Office field  
THEN The list of office options will displayed  
AND I can select an office on it  

**Scenario 3: Apply Date picker at Date field**  
GIVEN The “Change office request” popup is displayed  
WHEN I click on the calendar icon at Date field  
THEN Calendar is opened  
AND I can select the date from it  

**Scenario 4: Submit request successfully**  
GIVEN The “Change office request” popup is displayed  
WHEN I fill information to mandatory fields  
AND I click on Submit button  
THEN That request is sent to my PM successfully  

**US-013: APPLY FILTER FUNCTION**  

**Description:**  
As a user of W2, I want to have a filter function on the WFH request page so that all tasks are filtered by options and I can follow them easier  

**Acceptance Criteria:**  

**Scenario 1: Default of filter options**  
GIVEN I am on the “My Tasks” page  
WHEN I click on the Settings icon   
THEN The filter options will displayed, containing:  
* View by status (includes a slide button)  
* My Request (includes a slide button)  

**Scenario 2: Filter by status**  
GIVEN I am on the “My Tasks” page  
WHEN I click on the Settings icon   
AND I click on the slide button at “View by Status”  
THEN All tasks are divided into columns, includes:  
* Doing  
* Approved  
* Rejected  

**Scenario 3: Filter by tasks**  
GIVEN I am on the “My Tasks” page  
WHEN I click on the Settings icon   
AND I click on the slide button at “My requests”  
THEN All tasks that requested by me are shown on the page  


**6. ASSET & FACILITY PAGE**  

**US-014: Default of Device page**    

**Description:**  
As a user, I want to have a Device page which will contain the device request type only so that I will be able to find and manage them easier  

**Acceptance Criteria:**  

**Scenario 1: Default of Device Page**  

GIVEN I am on the homepage  
WHEN I clicks on “Device Request” option at the sidebar  
THEN The an new page is displayed containing:  
* Title: Task (top left corner)  
* Button: New task (top right corner)  
* Icon: Settings (right side of “New task” button)  
* Columns: Request, PM Approval, Approval & Reject  


**US-015: Device Request modal**  

**Description:**   
As a user, I want to have the Device Request modal at the Assets & Facilities page so that I can fill all necessary information and send the request to my PM when I want a new device provided.  

**Scenario 1: Default of Device Request modal**  
GIVEN I am at the Asset & Device page  
WHEN I click on “New Task” button  
THEN The “Device request” popup is displayed, containing:  
* Title:  “Device request” in the top middle  
* Icons: Close (top right corner)  
* Mandatory fields: Device (include Add button) & Due Date  
* Content textbox (optional)  
* Button: Submit (bottom right corner)  


**Scenario 2: Add button**  
GIVEN I am at the Asset & Device page  
WHEN I click on Add button (+) below the Device  
THEN New fields are displayed, containing:  
* Type  
* Device  
* Quantity  

**Scenario 3: Submit request successfully**  
GIVEN that I has opened the “Device request” popup  
WHEN I input information into mandatory fields  
AND I clicks on Submit button  
THEN That request is sent to my PM successfully  

**US-016: APPLY FILTER FUNCTION**  

**Description:**  
As a user of W2, I want to have a filter function on the WFH request page so that all tasks are filtered by options and I can follow them easier  

**Acceptance Criteria:**  
**Scenario 1: Default of filter options**  
GIVEN I am on the “My Tasks” page  
WHEN I click on the Settings icon 
THEN The filter options will displayed, containing:  
* View by status (includes a slide button)  
* My Request (includes a slide button)  

**Scenario 2: Filter by status**  
GIVEN I am on the “My Tasks” page  
WHEN I click on the Settings icon  
AND I click on the slide button at “View by Status”  
THEN All tasks are divided into columns, includes:  
* Doing  
* Approved  
* Rejected  

**Scenario 3: Filter by tasks**  
GIVEN I am on the “My Tasks” page  
WHEN I click on the Settings icon   
AND I click on the slide button at “My requests”  
THEN All tasks that requested by me are shown on the page  


**7. TASK DETAIL**  

**US-017: Create a task detail page**  

**Description:**  
As a user, I want to to a specific page when I access a specific task so that I can view its detailed information  

**Acceptance Criteria:**  

**Scenario: Default of a task detail**  
GIVEN I sent a type of request  
WHEN I click on that request  
THEN The task details page will be displayed, containing:  
* All the task information  
* Sub-task  
* Requester  
* Comment section  
* Task history section  

**US-018: Task Comment & Task History section**  

**Description**:   
As a user, I want to have a comment and history section under the task detail so that I can comment on it in order to let the participant in that task can keep track of that request and I can view all action of that task  

**Acceptance Criteria**  
**Scenario 1: Default of Task Comment & Task History section**  
GIVEN I am on a task detail  
WHEN I scroll the page down  
THEN I will see the Comment section is displayed, containing:  
* Tabs: Task Comment & Task History  
* Task Comment tabs is displayed with the textbox and send button  

**Scenario 2: Comment on a task**  
GIVEN I am on a task detail  
WHEN I click on the textbox under the Comment section  
AND I type a content  
AND I click on Send button  
THEN The content I’ve commented will displayed below the textbox  

**Scenario 3: View task history**  
GIVEN I am on a task detail  
WHEN I click on the Task History tab  
THEN All the actions related to that task will be displayed from the newest to oldest order  

**8. EMAIL NOTIFICATION**  

**US-019: Sent email notification** 

**Description:**  
As a user of W2, I want to receive an email notification announcing the status of request and it is linked to the task details after it is submitted so that I can follow the task progress easier  

**Acceptance Criteria:**  

Scenario 1: View the email notification  
GIVEN I has created a request on W2  
WHEN I submitted that request  
THEN An email notification will be sent to my email inbox  

**Scenario 2: View task detail on received email notification**  
GIVEN There’s a email notification about the request   
WHEN I open that email notification  
AND I click on “View Task Detail” at the end of the mail  
THEN I will be directed to that Task Detail page  


**9. HANDLE THE REQUEST**  

**US-020: PM approve/reject a request**  

**Description:**  
As a PM of NCC, I want to have a permission to handle the task submitted by my staff or myself when I view the task details so that I can approve or reject the requests they made  

**Acceptance Criteria:**  

**Scenario 1: The approval modal**  
GIVEN There’s a email notification about the request   
WHEN I open that email notification  
AND I click on “View Task Detail” at the end of the mail  
THEN I will be directed to that Task Detail page  
AND I will see the approval model below the task details, containing:  
* Title: PM Approval  
* Options: Approve & Reject  
* Textbox: Reason  
* Button: Submit  

**Scenario 2: Approve a request**  
GIVEN I am on the task detail  
WHEN I select on Approve option  
AND I click on Submit button  
THEN That task is approved successfully  

**Scenario 3: Reject a request**  
GIVEN I am on the task detail  
WHEN I select on Reject option  
AND I click on Submit button  
THEN That task is rejected successfully  

