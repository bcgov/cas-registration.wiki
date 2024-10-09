## Feature: Administration - Access

### Summary
The "Administration - Access" feature allows authorized users to enter the Administration section of the BCIERS application.

### Story
**As an** authenticated user with role `industry_user`, `industry_user_admin`,  
**I want to** access the Administration section via a BCIERS dashboard tile,  
**So that** I can manage administrative tasks related to the operators, operations, facilities, contacts, and access request.


### Expected Results
- From BCIERS dashboard, clicking the "Administration" tile, or links in the tile, directs to the Administration application.


## Feature: Contacts - View

### Summary
The "Contacts - View" feature allows authenticated users to locate and manage contact information.

### Story
**As an** authenticated user with `industry_user_admin` role, or `industry_user` role with access to an operator,  
**I want to** view a contacts grid with a filterable and searchable list of contacts,  
**So that** I can easily find and manage information.

### Expected Results
- Clicking "Contacts" dashboard tile directs to the contacts grid.
- The grid displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7763-4553&t=BzpzehtiXCvsBSWE-4).
- The grid includes functionality for filtering and searching through the list.
- The grid has actions: "Add Contact"; "View Details"


## Feature: Contacts - Contact - View

### Summary
The "Contacts - Contact - View" feature allows authenticated users to view information for a specific contact.

### Story
**As an** authorized user with `industry_user_admin` role, or `industry_user` role with access to an operator,  
**I want to** view the details of an existing contact,  
**So that** I can review the information.

### Expected Results
- Users can view a contact via the [Contacts grid](https://github.com/bcgov/cas-registration/wiki/Administration-%E2%80%90-External#feature-contacts---view).
- Clicking "View Details" directs to the form in read-mode.
- The form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7817-6&t=i4vDacOUQzX8ejvl-4).


## Feature: Contacts - Contact - Add

### Summary
The "Contacts - Contact - Add" feature allows authenticated users to add new contacts.

### Story
**As an** authorized user with `industry_user_admin` role,  
**I want to** add a new contact,  
**So that** I can manage the contacts.

### Expected Results
- Users can add a new contact via the [Contacts grid](https://github.com/bcgov/cas-registration/wiki/Administration-%E2%80%90-External#feature-contacts---view).
- Clicking "Add Contact" directs to the form in edit-mode.
- The form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7763-4690&t=i4vDacOUQzX8ejvl-4).
- If the contact is a BCIERS user, their information is pre-populated in the form.
- Completing fields and clicking "Submit" saves the changes and displays a confirmation message.


## Feature: Contacts - Contact - Edit

### Summary
The "Contacts - Contact - Edit" feature allows authenticated users to edit existing contact information.

### Story
**As an** authorized user with `industry_user_admin` role,  
**I want to** edit the details of an existing contact,  
**So that** I can update the information as needed.

### Expected Results
- Users can edit a contact via the [Contacts grid](https://github.com/bcgov/cas-registration/wiki/Administration-%E2%80%90-External#feature-contacts---view).
- Clicking "View Details" directs to the form in read-mode.
- The form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7817-6&t=i4vDacOUQzX8ejvl-4).
- Clicking "Edit" enables editing mode.
- Clicking "Submit" saves the changes and displays a confirmation message.

## Feature: Facilities - View

### Summary
The "Facilities - View" feature allows authenticated users to locate and manage facility information.

### Story
**As an** authorized user with `industry_user_admin` role, or `industry_user` role with access to an operator,  
**I want to** view the facilities of an operation,  
**So that** I can easily find and manage facilities.

### Expected Results
- Users can view facilities via the [Operations grid](https://github.com/bcgov/cas-registration/wiki/Administration-%E2%80%90-External#feature-operations---view)
- Clicking "View Facilities" directs to the facilities grid.
- The grid displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7817-186&t=gPlMCffm6dxODiyZ-0).
- The grid includes functionality for filtering and searching through the list.
- The grid has actions: "Add Facility"; "View Details"


## Feature: Facilities - Facility - View

### Summary
The "Facilities - Facility - View" feature allows authenticated users to view information for a specific facility.

### Story
**As an** authorized user with `industry_user_admin` role, or `industry_user` role with access to an operator,  
**I want to** view the details of an existing facility,  
**So that** I can review the information.

### Expected Results
- Users can view a facility via the [Facilities grid](https://github.com/bcgov/cas-registration/wiki/Administration-%E2%80%90-External#feature-facilities---view)
- Clicking "View Details" directs to the form in read-mode.
- Form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7817-494&t=i4vDacOUQzX8ejvl-4)


## Feature: Facilities - Facility - Add

### Summary
The "Facilities - Facility - Add" feature allows authenticated users to add new facilities.

### Story
**As an** authorized user with `industry_user_admin` role, or `industry_user` role with access to an operator,  
**I want to** add a new facility,  
**So that** I can manage facilities.

### Expected Results
- Users can add a facility via the [Facilities grid](https://github.com/bcgov/cas-registration/wiki/Administration-%E2%80%90-External#feature-facilities---view).
- Clicking "Add Facility" directs to the form in edit-mode for entering data.
- The form displays as designed:
  - [SFO Facility Form](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/OBPS-App-Designs?node-id=8471-1763&t=M2WIeqIxVnQwNDxr-4)
  - [LFO Facility Form](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/OBPS-App-Designs?node-id=9731-1223&t=M2WIeqIxVnQwNDxr-4)
- Completing fields and clicking "Submit" saves the changes and displays a confirmation message.

## Feature: Facilities - Facility - Edit

### Summary
The "Facilities - Facility - Edit" feature allows authenticated users to edit existing facility information.


### Story
**As an** authorized user with `industry_user_admin` role, or `industry_user` role with access to an operator,  
**I want to** edit the details of an existing facility,  
**So that** I can update the information as needed.


### Expected Results
- Users can view a facility via the [Facilities grid](https://github.com/bcgov/cas-registration/wiki/Administration-%E2%80%90-External#feature-facilities---view)
- Clicking "View Details" directs to the form in read-mode.
- Form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7817-494&t=i4vDacOUQzX8ejvl-4)
- Clicking "Edit" enables editing mode.
- Clicking "Submit" saves the changes and displays a confirmation message.

## Feature: Operations - View

### Summary
The "Operations - View" feature allows authenticated users to locate and manage operation information.

### Story
**As an** authorized user with `industry_user_admin` role, or `industry_user` role with access to an operator,  
**I want to** view the operations associated with my operator,  
**So that** I can easily find and manage operations.

### Expected Results
- Clicking "Operations" dashboard tile directs to the operations grid.
- The gird displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7861-688&t=CVbIoidgkkfqc1l0-0).
- The grid includes functionality for filtering and searching through the list.
- The grid has action columns: "View Facilities" and "View Operation Information".

## Feature: Operations - Operation - View

### Summary
The "Operations - Operation - View" feature allows authenticated users to view information for a specific operation.

### Story
**As an** authorized user with`industry_user_admin` role, or `industry_user` role with access to an operator,  
**I want to** view the details of an existing operation,  
**So that** I can review the information.

### Expected Results
- Users can view an operation via the [Operations grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-operations---view)
- Clicking "View Details" directs to the form in read-mode.
- Form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7763-4336&t=i4vDacOUQzX8ejvl-4)
- Clicking "Edit" enables editing mode.
- Clicking "Submit" saves the changes and displays a confirmation message.

## Feature: Operations - Operation - Edit

### Summary
The "Operations - Operation - Edit" feature allows authenticated users to edit a registered operation's information.

### Story
**As an** authorized user with `industry_user_admin` role, or `industry_user` role with access to an operator,  
**I want to** edit the details of a registered operation,  
**So that** I can update the information as needed.

### Expected Results
- Users can view an operation via the [Operations grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-operations---view)
- Clicking "View Details" directs to the form in read-mode.
- Form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7763-4336&t=i4vDacOUQzX8ejvl-4)
- Clicking "Edit" enables editing mode.
- Clicking "Submit" saves the changes and displays a confirmation message.


## Feature: Operator - Select an Operator

### Summary
The "Operator - Select" feature guides authenticated users through the process of selecting an operator within the system. This is a prerequisite to accessing and requesting access to the selected operator.

### Story
**As an** authenticated user with `industry_user` role, without access to an operator,
**I want to** select an existing operator,  
**So that** I can be approved to have access to the selected operator.

### Expected Results
- Clicking "Select an Operator" dashboard tile directs to form in edit-mode.
- Form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=15682-258&t=WndKz3L7DSBKHPBo-4).
- Users are guided through the process of selecting an operator, and requesting either operator access or operator administrative setup if the selected operator does not have a prime admin.


## Feature: Operator - Add an Operator

### Summary
The "Add Operator" feature

### Story
**As an** authenticated user with `industry_user` role, without access to an operator,
**I want to** add an operator,  
**So that** I can be an `admin` for an "Approved" operator.

### Expected Results
- Clicking "Select an Operator" dashboard tile directs to the form.
- Form displays link `Add Operator`.
- Clicking link `Add Operator` directs to the `Operator` form.
- Form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=15414-4601&t=WndKz3L7DSBKHPBo-4)
- Completing fields and clicking "Submit" saves the changes, creates a new approved `Operator` with the user assigned as `admin` and displays a confirmation message.


## Feature: Operator - My Operator

### Summary
The "Operator - View" feature allows authenticated users with approved access to an operator to view and update their operator information.

### Story
**As an** authorized user with `industry_user_admin` role, or `industry_user` role with access to an operator,  
**I want to** view the details of my operator,  
**So that** I can review the information.


### Expected Results
- Clicking "My Operator" dashboard tile directs to form in read-mode.
- Form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=15414-4601&t=WndKz3L7DSBKHPBo-4)



## Feature: Users and Access Requests - View

### Summary
The "Users and Access Requests - View" feature allows authenticated users to locate and manage users and user access requests.

### Story
**As an** authenticated user with `industry_user_admin` role,  
**I want to** view a users and user access grid with a filterable and searchable list of users and user requests,  
**So that** I can easily find and manage information.

### Expected Results
- Clicking "Users and User Access" dashboard tile directs to the users and user access grid.
- The grid displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=18084-6815&t=eSq3JnHjljdh4HX0-4)
- The grid has column cell actions: "User Role":"Approve":"Decline"
- For requests with status "Pending" column cell actions allow:
   - "User Role" - can set role to: "Admin":"Reporter"
   - "Approve" - sets request status to: "Approved"
   - "Decline" - sets request status to: "Declined"
